# Storing Passwords Securely

## Intro

일반 사용자들은 패스워드를 자신의 취향대로 선택한다. 생각보다 많은 사람들이 패스워드를 'batman123' 과 같이 (단순하고 쉽게, 경우에 따라서는 유추하기 쉽게) 사용한다. 이용자들의 암호를 어떻게 '암호화' 하여 저장할 수 있을까? SHA-1과 같은 해시 함수를 사용하여야 할까? 

하지만 SHA-1과 같은 해시 함수를 통해 패스워드를 해싱하는 것이 정답은 아니다. SHA-1로 해싱된 패드워드가 이미 해킹당한 전례가 있기 때문이다.

이 정리는, 보안 시스템의 여러 부분 중, 패스워드를 저장할 때 사용되는 Hash Function의 개념을 설명하고, 많은 웹 사이트에서 사용하고 있는 암호화 알고리즘의 안정성을 검토하며 어떤 암호화 알고리즘을 어떤 방식으로 써야 안전한지 설명한다.



## Password Storage

일반적으로 개발자는 두 가지중의 하나의 방법으로 사용자의 패스워드를 저장해 왔다.

1. Plain Text : 단순한 텍스트
2. Digiest of a one-way hash function : 단방향 해시 함수의 다이제스트

첫번째 선택지는 가장 최악이다. 웹서비스에 있어서 범죄나 다름없다. 아직도 이런 방법을 사용한다면 바꿔야 한다. 실제로 한 중견 개발자에게 spring framework로 개발한 간단한 웹 서비스의 코드를 보여드린 적이 있는데, 비밀번호를 저장하는 아주 단순한 로직을 보시더니 크게 혼쭐을 내셨다. (취업 준비중이었던 때이며, spring을 막 배우던 시기였음을 감안하더라도..) 아직도 첫 번째와 같은 방법을 사용한다면 당장 바꿔야 한다.

두번째 선택지는 그나마 낫다. 

## One-way Hash Functions

단방향 해시 함수는 수학적인 연산을 통해 원본 메세지를 변환하여 암호화된 메세지인 다이제스트를 생성한다 원본 메세지를 알면 암호화된 메세지를 구하기는 쉽지만 암호화된 메세지로는 원본 메세지를 구할 수 없어야 하며 이를 '단방향성' 이라고 한다.



예를 들어, 사용자의 패스워드가 `hunter2` 라면 이 문자열을 흔히 사용하는 해시 알고리즘은 SHA-256으로 인코딩하여 아래와 같은 값을 얻는다. (16진수 값)

```python
F52FBD32B2B3B86FF88EF6C490628285F482AF15DDCB29541F94BCF526A3F6C7
```

사용자가 계정을 만들고, 시스템은 사용자의 계정 정보를 저장한다. 하지만 비밀번호를 그대로 저장하지 않고, 단방향 해시 함수를 이용해 다이제스트로 변환 한 뒤에 저장한다. 

**시스템은 비밀번호를 그대로 기억할 필요도 없고, 사용자가 입력한 비밀번호를 Hash Function에서 변환한 값을 DB에 저장된 값과 비교만 하면 된다.**



대부분의 해시 함수는 원본 메세지에서 아주 일부만 변환 되더라도, 다이제스트는 아예 다른 것이 되어 버린다. 위의 `hunter2` 를 `hunter3`으로 바꾸어 인코딩 하면, 

```python
C705C20512F64F66D8853D88975A564846CFA6B3460AACC4DD8A147A23481F8A
```

가 되는 것이다. 이러한 특징을 [avalanche 효과](https://en.wikipedia.org/wiki/Avalanche_effect) 라고 하며, 사용자의 원본 패스워드를 공격자가 추론하기 어렵게 만드는 요소 중의 하나이다. 하지만, 이것 또한 안전할까?



## Cryptographic Hash Fucntions Are Not Password Hash Functions

아래는, Python에서 SHA-256을 통해 다이제스트를 생성하고 비교하는 예제이다.

```python
import hashlib

def getDigest(password):
  return hashlib.sha256(password).hexdigest()

def isPassword(password, digest):
  return getDigest(password) == digest
```



하지만, **Cryptographic Hash Function(암호화 해시 함수) 하나 패스워드를 '완전하게' 암호화하는 해시 함수는 아니다.** 그 이유 두가지를 소개한다.

#### Recognizability (인식 가능성)

동일한 문자열은 항상 같은 다이제스트를 리턴한다는 점이 바로 주된 문제점이다. 만일, 공격자가 전처리(pre-computing) 된 다이제스트를 가능한 한 많이 확보한다면, 탈취한 다이제스트와 비교해, 비밀번호를 유추해 낼 수도 있게 된다. 이렇게, 전처리 된 다이제스트의 집합을 Rainbow Table 이라고 하고, Rainbow Table을 이용한 공격을 Rainbow Attack(Dictionary Attack) 이라고 한다. 게다가 다른 사용자의 패스워드가 같으면 다이제스트도 같을 수밖에 없으므로, 한꺼번에 모두 정보가 탈취된다.

#### Speed

해시 함수는 암호화에 자주 사용되지만, 암호화를 위해 설계된 함수가 아니라 빠른 검색을 위해 고안된 함수이다. 일반적으로 해시 함수는 O(1)의 시간복잡도를 가진다. 하지만 이 빠른 속도가 오히려 공격자에게 득이 되기도 하는데, 해시 함수는 매우 빠르기 때문에, 공격자가 생성된 암호의 다이제스트를 습득한다면 임의의 문자열을 빠르게 해싱하여 습득한 다이제스트오 비교할 수 있다. **만약 해시 함수중 하나인 MD5를 사용했다면, 1초당 대략 56억개의 다이제스트를 대입할 수 있다.**

만약 패스워드가 충분히 길지 않거나, 복잡하지 않은 경우에는 그리 긴 시간이 걸리지 않는다. 그리고 *대부분 사용자의 패스워드는 여러 사이트에서 동일한 비밀번호를 사용한다.*

반면에 사용자들은 웹 사이트에서 패스워드를 인증하는데 걸리는 시간에는 그렇게 민감하지 않다. 사용자가 로그인하기 위해 아이디와 패스워드를 입력하고 확인버튼을 누르는 과정에 10초가 걸린다고 하면, 다이제스트를 생성하는데 0.1초 대신 1초가 소요된다고 해서 크게 신경쓰는 사람은 많지 않다. 즉, 해시 함수의 빠른 처리 속도는 사용자들보다는 공격자들에게 더 큰 편의성을 제공한다.



하지만 다행히도 여러 해결책이 있다.

#### Salting

Salt는 단방향 해시 펑션에서 아래와 같이 다이제스트를 생성할 때 추가되는 바이트 단위의 랜덤한 시퀀스이다. 예를 들어 `sw0rdf1sh!` 와 같은 패스워드가 있다고 하자. 그러면 다음과 같이 솔트가 붙어 해싱처리 된 비밀번호가 저장되게 된다.



`6zvz3ylalpkp03lua8r4yyzdoq7e2js2` + `sw0rdf1sh!` 



—> `ABED641ED251CCFDC84685BBA5E044C1868B5DDEE23E9C3A8905CF4E1C6A4513`

이 방법을 사용하면 사용자가 `sw0rdf1sh!` 의 다이제스트를 알아내도, 솔팅이 처리 된 대상으로 패스워드 일치 여부를 확인할 수 없다. 그리고 사용자별로 다른 솔트를 사용하면 같은 비밀번호를 사용하는 다른 사용자들 끼리의 패스워드도 알아낼 수 없다. 

이 방법을 사용할 때 솔트의 길이는 보통 32bytes 이상이 되어야 효과가 높다.

솔트가 추가된 코드는 아래와 같다.

```python
import base64
import hashlib
import os

def getDigest(password, salt=None):
  if not salt:
    salt = base64.b64encode(os.urandom(32))
  digest = hashlib.sha256(salt + password).hexdigest()
  return salt, digest

def isPassword(password, salt, digest):
  return getDigest(password,salt)[1] == digest

```



사용자의 패스워드 솔트와 다이제스트를 데이터베이스에 저장하고, `isPassword(providedPassword, storedSalt, storedDigest)`  를 로그인할 때 호출하여 비교한다.





#### Key Stretching

Key Stretching이란 **솔트와 패스워스를 해시함수로 다이제스트를 생성하고, 그 다이제스트로 다시 다이제스트를 생성하고, 그 다이제스트로 다시 다이제스트를 생성하고…** 와 같은 작업을 여러번 반복하는 작업을 말한다. 이러면, 입력한 패스워드를 동일한 횟수만큼 해시함수로 변환해야만 입력한 패스워드의 일치 여부를 확인 가능하다. 

잘 구현된 패스워드 저장 시스템은 하나의 패스워드가 해시함수의 속도 그대로 다이제스트를 생성하는 것이 아니라, 일부러 어느정도의 시간 (일반적으로 0.2초)이 소요되게 만든다.  이는 공격자가 해시함수의 빠른 속도를 이용해 **Brute Force** 한 공격을 막기 위함이다. 

- 일반적인 장비로 초당 50억개를 생성했지만, 초당 5개의 다이제스트만 생성하게 한다.

  -> Brute Force 공격의 차단

- 역설적이게도, PC의 사양이 좋아지면 그만큼 공격자들의 공격도 수월해진다. 반복해서 다이제스트를 생성하는 과정을 몇 번 더 추가해주는 것만으로 충분히 방어가 가능하다.

##### Key Stretching Sample

```python
import hashlib
import os

def getDigest(password):
  digest = hashlib.sha256(password).haxdigest()
  for x in range(0, 100001):
    digest = hashlib.sha256(digest).hexdigest()
  return digest
```

이해를 위한 심플 코드이다. 딱 한번의 다이제스트를 생성하는 것보다 훨씬 더 효과적인 방법이다. 하지만, 반복하는 횟수에 대해서는 논의가 필요하고 적절히 선택해야 한다.

##### Combine Salting and Key Stretching Sample

```python
import base64
import hashlib
import os

def getDigest(password, salt=None):
  if not salt:
    salt = base64.b64encode(os.urandom(32))
  digest = hashlib.sha256(salt + password).hexdigest()
  for x in range(0, 100001):
    digest = hashlib.sha256(digest).hexdigest()
 	return salt, digest

def isPassword(password, salt, digest):
  return getDigest(password, salt)[1] == digest
```

이렇게 간단하지만 Salting과 Key Stretching을 활용하여 패스워드를 안전하게 저장하는 기본 코드를 만들었다. 하지만, 이런 방식을 통해 패스워드를 암호화 하고 싶다면, **이미 검증된 암호화 시스템을 사용할 것을 권장** 한다. 

이렇게 하면, **암호화 시스템을 잘못 구현해서 발생하는 위협** 을 피할 수 있다.

##### 자신만의 암호화 시스템 구현하는 것의 Risk

- 취약점을 쉽게 파악할 수 없고,
- 취약점을 쉽게 테스트할 수 없고,
- 만약 취약점이 발견된다면 코드에 대해 정밀하게 알고 있는 사람은 당신 뿐이다.(개발자의 유지와 보수, 그리고 안정적인 시스템의 입장에서는 큰 타격!)

이미 이런 취약점을 가진 시스템은 여러 번 발견되었고, 피해를 입었으며, 아직까지도 사용되고 있다. 

그렇다면 선택할 수 있는 대안들은 어떤 것이 있을까?



## Adaptive Key Derivation Functions

Adaptive Key Derivation Function들은 위에서 논의한 것들을 완벽하게 보완할 수 있다. Salting과 Key Stretching을 반복하여 패스워드를 저장하고, 입력값을 추가하는 등 보안의 강도를 선택할 수 있다.

일반 MD5나 SHA와 같은 해시 함수를 사용하는 것보다 더욱 안정적이다.

- GPU장비들의 병렬화를 통한 공격을 어렵게 한다.



알려진 Adaptive Key Derivation Function 중에서 두가지를 소개한다.



#### PBKDF2

- 가장 널리 사용되는 Key Derivation Function은 PBKDF2 이다.
- Password-Based Key Derivation Function의 약자이며, 해시함수들의 컨테이너이다.
- 이미 검증된 해시함수들을 사용하고, 구현이 쉬우며, 여러 번의 반복되더라도 데이터의 손실이 거의 없다.



##### PBKDF2의 기본 파라미터

```pyton 
DIGEST = PBKDF2(PRF, Password, Salt, c, DLen)
```

- PRF : 난수 생성 함수 (해시 함수를 의미한다.)
- Password : 패스워드
- Salt : 솔트
- c : stretching 반복 횟수
- DLen : 생성될 다이제스트의 길이

PBKDF2는 NIST(National Institute of Standards and Technology, 미국표준기술연구소)에 의해서 승인된 알고리즘이고, 미국 정부 시스템에서도 사용한다. 또한 Django에서의 기본 암호화 알고리즘이다. 

#### Bcrypt

- 애초에 암호화된 패스워드를 저장하기 위해 설계되었다. 
- 보안에 집차하기로 유명한 OpenBSD에서 기본 암호 인증 메커니즘으로 사용되고 있고 앞으로 PBKDF2 보다 더 경쟁력이 있다고 여겨진다.
- work factor 라는 인자를 이용해서 하나의 다이제스트를 생성하는데 얼마만큼의 처리 과정을 수행할 지 결정한다. work factor를 조정하는 것만으로 간단하게 보안성을 높일 수 있다. (work factor는 PBKDF2에서 `c` 와 `salt` 를 합친 의미.)
- 일반적으로 PBKDF2보다 보안에선 안전하다고 여겨지지만 72bytes character를 입력값으로 받아야 하는 제약이 있다.
  - PBKDF2는 8bytes. 이는 반복이 많아짐에 따라 혹시 모를 데이터 손실이 있을 수 있다는 이야기이다. 



#### Implementation of PBKDF2 & Bcrypt 

PBKDF2와 Bcrypt는 널리 쓰이고, 안정성이 보장되었기 때문에, Spring Framework와 Django 모두에서 사용할 수 있다. 



##### In Django

```python
PASSWORD_HASHERS = [
    'django.contrib.auth.hashers.PBKDF2PasswordHasher',
    'django.contrib.auth.hashers.PBKDF2SHA1PasswordHasher',
    'django.contrib.auth.hashers.Argon2PasswordHasher',
    'django.contrib.auth.hashers.BCryptSHA256PasswordHasher',
]
```

- settings.py에 위와 같이 설정할 수 있다.
  - 기본적으로 PASSWORD_HASHERS[0]을 사용하게 되며 Default는 PBKDF2이다. 
  - 다른 Hasher를 사용하고 싶다면 순서를 위로 올려주고 필요한 라이브러리를 설치하면 된다.
  - format 
    - `<algorithm>$<iterations>$<salt>$<hash>`
  - [Reference](https://docs.djangoproject.com/en/2.2/topics/auth/passwords/)



##### In Spring Framework



```java
public interface PasswordEncoder{
  String encode(String rawPassword);
  boolean matches(String rawPassword, String encodedPassword);
}
...
...
  
//PBKDF2
Pbkdf2PasswordEncoder encoder = new Pbkdf2PasswordEncoder();
String result = encoder.encode("myPassword");
assertTrue(encoder.matches("myPassword", result));


...
...
//Bcrypt
BCryptPasswordEncoder encoder = new BCryptPasswordEncoder(16);
String result = encoder.encode("myPassword");
assertTrue(encoder.matches("myPassword", result));
```



- Spring Security에서 제공하는 비밀번호 암호화 모듈을 사용한다.

- Spring Security의 [Documentation](https://docs.spring.io/spring-security/site/docs/4.1.0.RELEASE/reference/htmlsingle/)

- format

  `n:salt:hash`

  

### References

[Password Security](https://patrickmn.com/security/storing-passwords-securely/)

[PBKDF2](https://ironmask.net/202)



