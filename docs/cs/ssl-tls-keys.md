# SSL/TLS · 공개키 · 암호키 개념 정리

TLS는 **공개키 암호로 상대가 진짜인지 확인하고 대칭키를 안전하게 합의한 뒤, 실제 데이터는 그 대칭키로 빠르게 암호화**하는 프로토콜이다.
SSL은 TLS의 옛 이름이고, 지금 실제로 쓰는 것은 TLS 1.2와 TLS 1.3이다.

---

## 1. 암호키의 두 종류

| 구분 | 대칭키 (Symmetric) | 비대칭키 = 공개키 암호 (Asymmetric) |
| --- | --- | --- |
| 키 개수 | 1개 (암호화·복호화에 같은 키) | 2개 한 쌍 (공개키 + 개인키) |
| 속도 | 빠름 | 대칭키보다 수백~수천 배 느림 |
| 약점 | 키를 상대에게 **어떻게 안전하게 전달하나** | 느려서 대량 데이터 암호화에 부적합 |
| 대표 알고리즘 | AES-128/256, ChaCha20 | RSA(2048비트 이상), ECC(P-256, X25519, Ed25519) |
| TLS에서 하는 일 | 실제 데이터(HTTP 요청·응답) 암호화 | 서버 신원 확인(서명), 대칭키 합의 |

> 비유: 대칭키는 **집 열쇠 하나를 복사해 나눠 갖는 것**이고, 공개키 암호는 **누구나 넣을 수 있지만 주인만 열 수 있는 우편함**이다.

---

## 2. 공개키와 개인키

키 한 쌍은 수학적으로 연결되어 있지만, 공개키로 개인키를 알아낼 수는 없다.

| | 공개키 (Public Key) | 개인키 (Private Key) |
| --- | --- | --- |
| 공개 범위 | 누구에게나 공개 (인증서에 들어 있음) | 소유자만 보관, 절대 유출 금지 |
| 파일 예 | `server.crt` 안에 포함 | `server.key` |

공개키 암호는 쓰는 방향에 따라 두 가지 용도가 있다.

| 용도 | 누구의 키로 잠그나 | 누구의 키로 여나 | 보장하는 것 |
| --- | --- | --- | --- |
| **암호화** | 받는 사람의 **공개키** | 받는 사람의 **개인키** | 기밀성: 받는 사람만 읽을 수 있음 |
| **전자서명** | 보내는 사람의 **개인키**로 서명 | 보내는 사람의 **공개키**로 검증 | 인증·무결성: 그 사람이 보냈고 바뀌지 않았음 |

```text
[암호화]   평문 ──(B의 공개키)──▶ 암호문 ──(B의 개인키)──▶ 평문      → B만 읽는다
[서명]     문서 해시 ──(A의 개인키)──▶ 서명 ──(A의 공개키로 검증)──▶ OK  → A가 썼다
```

### 하이브리드 방식

공개키 암호는 느리기 때문에 데이터 전체를 공개키로 암호화하지 않는다.
**공개키 암호로 대칭키만 안전하게 정하고, 데이터는 대칭키로 암호화**한다. TLS, PGP, SSH가 모두 이 방식이다.

---

## 3. 인증서와 CA — "이 공개키가 진짜 그 서버 것인가?"

공개키만 받으면 중간자(MITM)가 자기 공개키를 끼워 넣어도 구분할 수 없다.
그래서 **믿을 수 있는 기관(CA)이 "이 공개키는 example.com의 것"이라고 서명**해 준 문서를 쓴다. 이것이 **인증서(X.509)** 이다.

인증서에 들어 있는 주요 항목:

| 항목 | 내용 |
| --- | --- |
| Subject / SAN | 인증서 주인 도메인 (`example.com`, `*.example.com`) |
| Public Key | 서버의 공개키 |
| Issuer | 발급한 CA |
| Validity | 유효기간 (Not Before ~ Not After) |
| Signature | 발급 CA가 개인키로 한 서명 |

### 인증서 체인

```text
Root CA 인증서          ← OS·브라우저·JDK(cacerts)에 미리 설치된 "신뢰 저장소"
   │ 서명
Intermediate CA 인증서   ← 서버가 함께 보내줘야 함
   │ 서명
서버(Leaf) 인증서        ← example.com
```

클라이언트는 서버 인증서의 서명을 위로 따라 올라가며 검증하고, 끝이 자기 신뢰 저장소의 Root CA에 닿으면 신뢰한다.
서버가 중간 인증서를 빠뜨리면 브라우저에서는 되는데 Java·curl에서는 실패하는 일이 흔하다.

---

## 4. SSL vs TLS

| 버전 | 발표 | 상태 |
| --- | --- | --- |
| SSL 2.0 / 3.0 | 1995 / 1996 (Netscape) | 폐기 (POODLE 등 취약점) |
| TLS 1.0 / 1.1 | 1999 / 2006 | 폐기 (RFC 8996, 2021) |
| **TLS 1.2** | 2008 (RFC 5246) | 사용 중 |
| **TLS 1.3** | 2018 (RFC 8446) | 사용 중, 권장 |

"SSL 인증서", "SSL 설정"이라는 말은 관습적으로 남아 있을 뿐, 실제로는 TLS다.

---

## 5. TLS 1.3 핸드셰이크

```text
Client                                              Server
  │── ClientHello ─────────────────────────────────▶│  지원 암호군, 키 공유값(ECDHE 공개값), SNI
  │                                                  │
  │◀──────────────────────────────── ServerHello ───│  선택한 암호군, 서버 키 공유값
  │      ── 여기서부터 양쪽이 같은 대칭키를 계산, 이후 전부 암호화 ──
  │◀──────────────────────────────── Certificate ───│  서버 인증서 체인
  │◀────────────────────────── CertificateVerify ───│  서버 개인키로 핸드셰이크 내용에 서명
  │◀─────────────────────────────────── Finished ───│
  │── Finished ────────────────────────────────────▶│
  │═══════════ 대칭키(AES-GCM 등)로 HTTP 데이터 송수신 ═══════════│
```

1. **키 합의 (ECDHE)**: 양쪽이 임시 키 쌍을 만들어 공개값만 교환한다. 각자 상대 공개값과 자기 개인값으로 **같은 비밀값**을 계산한다. 비밀값 자체는 네트워크에 흐르지 않는다.
2. **서버 인증**: 서버는 인증서의 공개키에 대응하는 **개인키로 서명**(CertificateVerify)한다. 클라이언트는 인증서 체인과 서명을 검증해 "진짜 example.com"임을 확인한다.
3. **데이터 암호화**: 합의한 비밀값에서 대칭키를 뽑아 AES-GCM이나 ChaCha20-Poly1305로 암호화한다.

### 흔한 오해: "서버 공개키로 대칭키를 암호화해 보낸다"

TLS 1.2의 **RSA 키 교환** 방식이 그랬다. 이 방식은 서버 개인키가 나중에 유출되면 **과거에 녹화된 트래픽까지 전부 복호화**된다.
TLS 1.3은 이 방식을 없애고 매 연결마다 임시 키(ECDHE)를 쓴다. 그래서 개인키가 유출돼도 지난 통신은 안전하다. 이를 **전방향 안전성(Forward Secrecy)** 이라고 한다.
TLS 1.3에서 인증서 공개키는 **암호화가 아니라 서명 검증**에만 쓰인다.

### TLS 1.2와 1.3 비교

| 항목 | TLS 1.2 | TLS 1.3 |
| --- | --- | --- |
| 핸드셰이크 왕복 | 2-RTT | 1-RTT (재접속 시 0-RTT 가능) |
| 키 교환 | RSA 또는 (EC)DHE | (EC)DHE만 |
| 전방향 안전성 | 설정에 따라 다름 | 항상 |
| 인증서 전송 | 평문 | 암호화 |
| 암호군 예 | `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` | `TLS_AES_128_GCM_SHA256` |

---

## 6. 용어 정리

| 용어 | 뜻 |
| --- | --- |
| 해시 (SHA-256) | 임의 길이 데이터를 고정 길이 값으로 요약. 되돌릴 수 없고, 1비트만 바뀌어도 결과가 완전히 달라짐 |
| MAC / AEAD | 데이터가 변조되지 않았음을 확인하는 값. AES-GCM은 암호화와 무결성 검사를 함께 하는 AEAD |
| CSR | 인증서 서명 요청. 공개키와 도메인 정보를 담아 CA에 제출 |
| SNI | ClientHello에 접속할 도메인 이름을 적는 확장. 한 IP에서 여러 도메인 인증서를 구분 |
| mTLS | 서버뿐 아니라 **클라이언트도 인증서를 제출**하는 상호 인증. 서비스 간 통신(K8s, Istio)에 많이 씀 |
| PEM / DER | 인증서·키 파일 형식. PEM은 `-----BEGIN ...-----`로 시작하는 Base64 텍스트, DER은 바이너리 |
| Keystore / Truststore | Java에서 **내 인증서+개인키** 보관소 / **신뢰할 CA 인증서** 보관소 |

---

## 7. 실습 명령어

```bash
# 서버의 인증서 체인과 협상된 TLS 버전·암호군 확인
openssl s_client -connect example.com:443 -servername example.com </dev/null

# 인증서 파일 내용 보기 (도메인, 발급자, 유효기간)
openssl x509 -in server.crt -noout -subject -issuer -dates -ext subjectAltName

# 인증서 만료일만 바로 확인
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
  | openssl x509 -noout -enddate

# 개인키 + CSR 생성 (ECDSA P-256)
openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -nodes \
  -keyout server.key -out server.csr -subj "/CN=example.com"

# 테스트용 자체 서명 인증서 (365일)
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout server.key -out server.crt -subj "/CN=localhost"
```

### Java에서 자주 만나는 오류

`PKIX path building failed: unable to find valid certification path to requested target`

Java가 서버 인증서를 자기 신뢰 저장소(`$JAVA_HOME/lib/security/cacerts`)의 CA까지 이어서 검증하지 못했다는 뜻이다.
원인은 대개 사내 CA·자체 서명 인증서를 쓰거나, 서버가 중간 인증서를 보내지 않은 경우다.

```bash
# 사내 CA 인증서를 별도 truststore에 추가
keytool -importcert -alias company-ca -file company-ca.crt \
  -keystore truststore.jks -storepass changeit -noprompt

# 애플리케이션 실행 시 지정
java -Djavax.net.ssl.trustStore=truststore.jks \
     -Djavax.net.ssl.trustStorePassword=changeit -jar app.jar
```

인증서 검증을 끄는 코드(모든 인증서를 신뢰하는 `TrustManager`)는 MITM을 그대로 허용하므로 쓰지 않는다.
