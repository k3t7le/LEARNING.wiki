HSM 장비를 이용해 인증서 체인을 구성하고, **CSR에 서명 요청**을 하려면 다음과 같은 절차를 거칩니다. 이 작업에서는 HSM에 저장된 SubCA의 개인 키로 서명하는 방식이므로, CSR 요청을 SubCA를 통해 처리하고 이를 최종적으로 체인에 연결합니다.

### 1. CSR 준비
- 하위 인증서(예: End-entity 인증서)를 발급받고자 하는 엔터티에서 **CSR**을 생성합니다.
- 이 CSR에는 발급받을 인증서의 **주체 정보**(Subject)와 **공개 키**가 포함됩니다.

### 2. HSM에 SubCA 키 쌍 준비 및 확인
- HSM에는 **SubCA의 개인 키**와 **공개 키 인증서**가 있어야 합니다.
- SubCA의 키가 HSM에 저장되어 있는지 확인하고, 해당 키에 대한 별칭(Alias)을 기억합니다.

### 3. HSM으로 서명 요청 보내기
- Java나 기타 프로그래밍 언어로 HSM API를 호출하여, HSM에 **CSR 서명 요청**을 전달합니다.
- HSM의 제공 라이브러리 또는 SDK에 따라 `ContentSigner` 인터페이스 등을 활용하여 서명할 수 있습니다.

### 예제: Java 코드로 HSM을 통한 서명
다음은 Java 코드에서 HSM의 SubCA 키로 서명하여 인증서를 생성하는 방법의 예제입니다.

```java
import org.bouncycastle.pkcs.PKCS10CertificationRequest;
import org.bouncycastle.asn1.x509.Certificate;
import org.bouncycastle.asn1.x509.CertificateFactory;
import org.bouncycastle.operator.ContentSigner;
import org.bouncycastle.operator.jcajce.JcaContentSignerBuilder;
import com.ncipher.provider.km.nCipherKM;

import java.security.KeyStore;
import java.security.PrivateKey;
import java.security.Security;
import java.util.Base64;

public class HSMCertificateSigner {

    private static final String HSM_PROVIDER = "nCipherKM"; // HSM provider
    private static final String SUBCA_ALIAS = "subca_key_alias"; // SubCA 키 별칭
    private static KeyStore ks;

    public static void main(String[] args) throws Exception {
        Security.addProvider(new nCipherKM());
        
        // HSM에서 SubCA 개인 키 가져오기
        ks = KeyStore.getInstance("nCipher.sworld", HSM_PROVIDER);
        ks.load(null, null);
        PrivateKey subCAPrivateKey = (PrivateKey) ks.getKey(SUBCA_ALIAS, null);

        // 이미 존재하는 CSR 불러오기
        PKCS10CertificationRequest csr = loadCSR("path/to/csr.csr");
        
        // CSR 서명 및 인증서 생성
        Certificate signedCertificate = signCSRWithHSM(csr, subCAPrivateKey);
        
        System.out.println("Signed Certificate:\n" + Base64.getEncoder().encodeToString(signedCertificate.getEncoded()));
    }

    // CSR 서명 메서드
    public static Certificate signCSRWithHSM(PKCS10CertificationRequest csr, PrivateKey signingKey) throws Exception {
        ContentSigner signer = new JcaContentSignerBuilder("SHA256withECDSA")
                .setProvider(HSM_PROVIDER)
                .build(signingKey);

        // CSR에 서명하여 인증서 발급
        // 실제 구현에서는 인증서 생성 로직 및 HSM API 사용 필요
        // 이 예시는 개략적인 서명 절차만 설명합니다.
        
        CertificateFactory certFactory = CertificateFactory.getInstance("X.509");
        return certFactory.generateCertificate(csr, signer);
    }

    // CSR 파일 불러오기
    public static PKCS10CertificationRequest loadCSR(String csrPath) {
        // CSR 파일에서 내용을 읽어와 PKCS10CertificationRequest 생성
    }
}
```

### 설명
1. **HSM 키 불러오기**: HSM에서 SubCA의 개인 키를 가져와 사용합니다.
2. **CSR 서명**: `ContentSigner`를 통해 CSR에 서명하여 인증서를 발급합니다.
3. **인증서 생성**: 서명된 인증서를 최종적으로 생성해 출력합니다.

### 4. 발급된 인증서와 인증서 체인 구성
- 서명된 인증서에 대해 Root CA와 SubCA의 인증서를 연결해 **인증서 체인**을 만듭니다.
- 이 체인은 최종 사용자가 인증서를 신뢰할 수 있도록 합니다.

> 각 HSM마다 API가 다를 수 있으므로 HSM 제조사의 SDK와 API 문서를 참고하여 서명 절차를 조정해야 합니다.