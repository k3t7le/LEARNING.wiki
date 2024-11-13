SubCA 인증서를 HSM 장비에 저장하려면 보통 **HSM 제조사에서 제공하는 관리 툴**이나 **CLI 명령어**를 사용하여 인증서를 업로드합니다. 각 HSM 장비의 사용 방법에 따라 다소 차이가 있지만, 일반적으로 다음 절차를 통해 SubCA 인증서를 HSM에 저장할 수 있습니다.

### 1. 인증서 준비
- SubCA 인증서는 PEM 형식(`.pem`) 또는 DER 형식(`.cer` 또는 `.crt`)의 파일로 준비되어 있어야 합니다.
- 인증서 파일이 올바르게 인코딩되어 있는지 확인하고, HSM이 지원하는 인코딩 형식에 맞추어 준비합니다.

### 2. HSM 명령어 또는 API 사용
각 HSM 제조사별 명령어 또는 API 사용 방법이 다르므로 nShield HSM을 예로 들어 설명하겠습니다.

#### 예시: nShield HSM 명령어 (`nFast` CLI 사용)
nShield HSM의 `nFast` 명령어를 통해 인증서를 업로드할 수 있습니다. 이 작업은 보통 관리자 권한을 필요로 하며, 인증서 저장 시 별칭(Alias)을 지정할 수 있습니다.

```bash
# 인증서 파일을 HSM에 업로드하는 명령어
nfkminfo -i subca_certificate.pem -k subca_key_alias
```

#### 설명
- `-i subca_certificate.pem`: 저장할 SubCA 인증서 파일의 경로와 이름입니다.
- `-k subca_key_alias`: 인증서에 대한 별칭을 설정하여 추후 사용할 때 별칭으로 쉽게 참조할 수 있게 합니다.

> 명령어와 파라미터는 HSM의 제조사와 버전에 따라 달라질 수 있으므로, HSM의 사용자 설명서나 명령어 레퍼런스를 참조하여 사용해야 합니다.

### 3. 인증서 저장 확인
업로드가 완료된 후에는, 저장된 인증서가 제대로 HSM에 있는지 확인하기 위해 다음 명령어를 사용할 수 있습니다.

```bash
nfkminfo -l
```

이 명령어는 HSM에 저장된 인증서 및 키 목록을 보여줍니다. 원하는 SubCA 인증서가 리스트에 표시되는지 확인합니다.

### 4. 프로그래밍 방식으로 저장 (Java 예제)
nCipher 또는 다른 HSM SDK에서는 프로그래밍 방식으로 HSM에 인증서를 저장할 수도 있습니다. `KeyStore` API를 사용해 HSM에 인증서를 추가하는 예시는 다음과 같습니다.

```java
import java.io.FileInputStream;
import java.security.KeyStore;
import java.security.cert.CertificateFactory;
import java.security.cert.X509Certificate;

public class StoreCertificateInHSM {

    private static final String HSM_PROVIDER = "nCipherKM"; // HSM provider
    private static final String CERTIFICATE_ALIAS = "subca_cert_alias";

    public static void main(String[] args) throws Exception {
        // HSM KeyStore 열기
        KeyStore ks = KeyStore.getInstance("nCipher.sworld", HSM_PROVIDER);
        ks.load(null, null); // 비밀번호가 필요하지 않은 경우 null 사용

        // 인증서 파일 로드
        FileInputStream fis = new FileInputStream("path/to/subca_certificate.pem");
        CertificateFactory certFactory = CertificateFactory.getInstance("X.509");
        X509Certificate certificate = (X509Certificate) certFactory.generateCertificate(fis);
        fis.close();

        // HSM에 인증서 저장
        ks.setCertificateEntry(CERTIFICATE_ALIAS, certificate);

        System.out.println("Certificate stored in HSM with alias: " + CERTIFICATE_ALIAS);
    }
}
```

### 설명
1. **인증서 로드**: `subca_certificate.pem` 인증서를 로드합니다.
2. **KeyStore에 저장**: HSM의 `KeyStore`에 접근하여 해당 인증서를 `CERTIFICATE_ALIAS`라는 별칭으로 저장합니다.
   
> 이 방법을 통해 HSM에서 SubCA 인증서를 관리하고, 이후 서명 및 검증 작업에서 활용할 수 있습니다.