# BÀI TẬP 5 – Sáng tạo: Thiết kế Cổng Giải mã Cấu hình Bảo mật

**Họ và tên:** Đỗ Hoàng Anh  
**Môn học:** IT212 – Ứng dụng AI trong học tập  
**Session:** 07 – Kỹ thuật đặt Prompt nâng cao (Phần 2)

## 1. Ý đồ thiết kế

Module `SecurityDecryptor` nhận chuỗi mật khẩu cơ sở dữ liệu đã mã hóa và khóa bí mật từ cấu hình hoặc biến môi trường. Thiết kế sử dụng AES-GCM vì đây là chế độ mã hóa có xác thực tính toàn vẹn, giúp phát hiện dữ liệu bị thay đổi hoặc dùng sai khóa.

Quy ước đầu vào:

- `encryptedPassword`: chuỗi Base64 của dữ liệu theo cấu trúc `IV 12 byte + ciphertext kèm GCM tag`.
- `secretKey`: chuỗi Base64 của AES key có độ dài sau giải mã là 16, 24 hoặc 32 byte.
- Khi đầu vào rỗng, key `null`, key sai hoặc dữ liệu bị thay đổi, hệ thống ném `DecryptionException`.
- Log chỉ ghi loại lỗi và thông tin kỹ thuật cần thiết; không ghi mật khẩu gốc, mật khẩu mã hóa hoặc khóa bí mật.

## 2. Prompt gửi AI

```text
[Role]
Đóng vai Security Engineer chuyên Java 17 và bảo mật ứng dụng tài chính.

[Context]
Tôi cần xây dựng module SecurityDecryptor để giải mã Database Password đã mã hóa AES. Dữ liệu mã hóa đến từ Config String hoặc biến môi trường. encryptedPassword là Base64 của payload gồm IV 12 byte nối với ciphertext và GCM authentication tag. secretKey là Base64 của AES key.

[Task]
Hãy sinh mã Java 17 hoàn chỉnh cho:
1. Lớp SecurityDecryptor có phương thức:
   public String decrypt(String encryptedPassword, String secretKey)
       throws DecryptionException
2. Lớp DecryptionException tùy chỉnh.
3. Lớp JUnit 5 test cho toàn bộ hành vi quan trọng.

[Constraints]
- Chỉ dùng thư viện bảo mật mặc định của Java, đặc biệt javax.crypto và javax.crypto.spec.
- Dùng AES/GCM/NoPadding; không dùng AES/ECB.
- Key sau khi Base64 decode chỉ hợp lệ khi dài 16, 24 hoặc 32 byte.
- encryptedPassword và secretKey không được null, rỗng hoặc chỉ có khoảng trắng.
- Bắt BadPaddingException và InvalidKeyException; chuyển chúng thành DecryptionException.
- Xử lý cả Base64 lỗi, payload quá ngắn và lỗi thuật toán một cách an toàn.
- Không log hoặc đưa vào exception message mật khẩu gốc, encryptedPassword hoặc secretKey.
- Log an toàn bằng java.util.logging.Logger; log WARN cho lỗi dữ liệu/khoá và ERROR cho lỗi hệ thống.
- Không trả về null để che giấu lỗi.

[What-if]
Chuyện gì xảy ra nếu encryptedPassword rỗng, secretKey null, secretKey sai, hoặc encryptedPassword bị sửa đổi? Hãy giải thích ngắn gọn cách code bắt các lỗi đó, bao gồm BadPaddingException và InvalidKeyException, ném DecryptionException và giữ log không rò rỉ dữ liệu nhạy cảm.

[Output format]
1. Phân tích ngắn gọn kịch bản What-if.
2. Mã nguồn SecurityDecryptor.java hoàn chỉnh.
3. Mã nguồn DecryptionException.java hoàn chỉnh.
4. Mã nguồn SecurityDecryptorTest.java dùng JUnit 5, bao phủ ít nhất: giải mã thành công, encryptedPassword null/rỗng, secretKey null/rỗng, secretKey sai, Base64 lỗi và payload bị chỉnh sửa.
```

## 3. Minh chứng thực tế – Nhật ký chat dạng text/markdown

### Lượt 1 – Nội dung gửi AI

```text
[Role]
Đóng vai Security Engineer chuyên Java 17 và bảo mật ứng dụng tài chính.

[Context]
Tôi cần xây dựng module SecurityDecryptor để giải mã Database Password đã mã hóa AES. Dữ liệu mã hóa đến từ Config String hoặc biến môi trường. encryptedPassword là Base64 của payload gồm IV 12 byte nối với ciphertext và GCM authentication tag. secretKey là Base64 của AES key.

[Task]
Hãy sinh mã Java 17 hoàn chỉnh cho:
1. Lớp SecurityDecryptor có phương thức:
   public String decrypt(String encryptedPassword, String secretKey)
       throws DecryptionException
2. Lớp DecryptionException tùy chỉnh.
3. Lớp JUnit 5 test cho toàn bộ hành vi quan trọng.

[Constraints]
- Chỉ dùng thư viện bảo mật mặc định của Java, đặc biệt javax.crypto và javax.crypto.spec.
- Dùng AES/GCM/NoPadding; không dùng AES/ECB.
- Key sau khi Base64 decode chỉ hợp lệ khi dài 16, 24 hoặc 32 byte.
- encryptedPassword và secretKey không được null, rỗng hoặc chỉ có khoảng trắng.
- Bắt BadPaddingException và InvalidKeyException; chuyển chúng thành DecryptionException.
- Xử lý cả Base64 lỗi, payload quá ngắn và lỗi thuật toán một cách an toàn.
- Không log hoặc đưa vào exception message mật khẩu gốc, encryptedPassword hoặc secretKey.
- Log an toàn bằng java.util.logging.Logger; log WARN cho lỗi dữ liệu/khoá và ERROR cho lỗi hệ thống.
- Không trả về null để che giấu lỗi.

[What-if]
Chuyện gì xảy ra nếu encryptedPassword rỗng, secretKey null, secretKey sai, hoặc encryptedPassword bị sửa đổi? Hãy giải thích ngắn gọn cách code bắt các lỗi đó, bao gồm BadPaddingException và InvalidKeyException, ném DecryptionException và giữ log không rò rỉ dữ liệu nhạy cảm.

[Output format]
1. Phân tích ngắn gọn kịch bản What-if.
2. Mã nguồn SecurityDecryptor.java hoàn chỉnh.
3. Mã nguồn DecryptionException.java hoàn chỉnh.
4. Mã nguồn SecurityDecryptorTest.java dùng JUnit 5, bao phủ ít nhất: giải mã thành công, encryptedPassword null/rỗng, secretKey null/rỗng, secretKey sai, Base64 lỗi và payload bị chỉnh sửa.
```

### Lượt 1 – Phản hồi AI

#### Phân tích What-if

- Nếu `encryptedPassword` rỗng hoặc `secretKey` là `null`, phương thức kiểm tra đầu vào ngay từ đầu và ném `DecryptionException`.
- Nếu `secretKey` sai nhưng vẫn có độ dài AES hợp lệ, AES-GCM không xác thực được authentication tag. Java ném `BadPaddingException` hoặc `AEADBadTagException` và code chuyển thành `DecryptionException`.
- Nếu key có độ dài không hợp lệ hoặc provider từ chối key, code bắt `InvalidKeyException` và chuyển thành `DecryptionException`.
- Nếu dữ liệu Base64 lỗi, payload quá ngắn hoặc ciphertext bị sửa đổi, code không trả mật khẩu giả; thay vào đó ném `DecryptionException`.
- Logger chỉ ghi loại sự cố và tên class exception; không ghi mật khẩu, chuỗi mã hóa hoặc secret key.

#### File: `DecryptionException.java`

```java
package com.quickpay.security;

public class DecryptionException extends Exception {

    public DecryptionException(String message) {
        super(message);
    }

    public DecryptionException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

#### File: `SecurityDecryptor.java`

```java
package com.quickpay.security;

import javax.crypto.BadPaddingException;
import javax.crypto.Cipher;
import javax.crypto.IllegalBlockSizeException;
import javax.crypto.NoSuchPaddingException;
import javax.crypto.SecretKey;
import javax.crypto.spec.GCMParameterSpec;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;
import java.security.InvalidKeyException;
import java.security.NoSuchAlgorithmException;
import java.util.Arrays;
import java.util.Base64;
import java.util.logging.Level;
import java.util.logging.Logger;

public final class SecurityDecryptor {

    private static final Logger LOGGER =
            Logger.getLogger(SecurityDecryptor.class.getName());

    private static final String AES_ALGORITHM = "AES";
    private static final String TRANSFORMATION = "AES/GCM/NoPadding";
    private static final int GCM_TAG_LENGTH_BITS = 128;
    private static final int IV_LENGTH_BYTES = 12;
    private static final int GCM_TAG_LENGTH_BYTES = 16;
    private static final int MINIMUM_PAYLOAD_LENGTH =
            IV_LENGTH_BYTES + GCM_TAG_LENGTH_BYTES;

    public String decrypt(String encryptedPassword, String secretKey)
            throws DecryptionException {

        validateRequiredText(encryptedPassword, "encryptedPassword");
        validateRequiredText(secretKey, "secretKey");

        byte[] encryptedPayload =
                decodeBase64(encryptedPassword, "encryptedPassword");
        byte[] keyBytes = decodeBase64(secretKey, "secretKey");

        validatePayloadLength(encryptedPayload);
        validateAesKeyLength(keyBytes);

        byte[] iv = Arrays.copyOfRange(
                encryptedPayload,
                0,
                IV_LENGTH_BYTES
        );
        byte[] ciphertextWithTag = Arrays.copyOfRange(
                encryptedPayload,
                IV_LENGTH_BYTES,
                encryptedPayload.length
        );

        SecretKey aesKey = new SecretKeySpec(keyBytes, AES_ALGORITHM);

        try {
            Cipher cipher = Cipher.getInstance(TRANSFORMATION);
            GCMParameterSpec gcmSpec =
                    new GCMParameterSpec(GCM_TAG_LENGTH_BITS, iv);

            cipher.init(Cipher.DECRYPT_MODE, aesKey, gcmSpec);

            byte[] decryptedBytes = cipher.doFinal(ciphertextWithTag);

            LOGGER.fine("Giai ma cau hinh bao mat thanh cong.");
            return new String(decryptedBytes, StandardCharsets.UTF_8);
        } catch (BadPaddingException exception) {
            LOGGER.warning(
                    "Giai ma that bai do du lieu khong hop le hoac khoa khong phu hop."
            );

            throw new DecryptionException(
                    "Khong the giai ma cau hinh bao mat.",
                    exception
            );
        } catch (InvalidKeyException exception) {
            LOGGER.warning(
                    "Giai ma that bai do khoa AES khong hop le."
            );

            throw new DecryptionException(
                    "Khoa giai ma khong hop le.",
                    exception
            );
        } catch (
                NoSuchAlgorithmException
                        | NoSuchPaddingException
                        | IllegalBlockSizeException exception
        ) {
            LOGGER.log(
                    Level.SEVERE,
                    "Khong the khoi tao bo giai ma AES. Loai loi: {0}",
                    exception.getClass().getSimpleName()
            );

            throw new DecryptionException(
                    "He thong khong the khoi tao bo giai ma.",
                    exception
            );
        }
    }

    private void validateRequiredText(String value, String fieldName)
            throws DecryptionException {

        if (value == null || value.isBlank()) {
            LOGGER.warning("Yeu cau giai ma bi tu choi do thieu du lieu bat buoc.");

            throw new DecryptionException(
                    fieldName + " khong duoc null, rong hoac chi co khoang trang."
            );
        }
    }

    private byte[] decodeBase64(String value, String fieldName)
            throws DecryptionException {

        try {
            return Base64.getDecoder().decode(value);
        } catch (IllegalArgumentException exception) {
            LOGGER.warning("Yeu cau giai ma bi tu choi do Base64 khong hop le.");

            throw new DecryptionException(
                    fieldName + " khong phai chuoi Base64 hop le.",
                    exception
            );
        }
    }

    private void validatePayloadLength(byte[] encryptedPayload)
            throws DecryptionException {

        if (encryptedPayload.length < MINIMUM_PAYLOAD_LENGTH) {
            LOGGER.warning("Yeu cau giai ma bi tu choi do payload qua ngan.");

            throw new DecryptionException(
                    "Du lieu ma hoa khong dung cau truc AES-GCM."
            );
        }
    }

    private void validateAesKeyLength(byte[] keyBytes)
            throws DecryptionException {

        int keyLength = keyBytes.length;

        if (keyLength == 16 || keyLength == 24 || keyLength == 32) {
            return;
        }

        LOGGER.warning("Yeu cau giai ma bi tu choi do do dai khoa AES khong hop le.");

        throw new DecryptionException(
                "Khoa AES sau khi giai ma Base64 phai dai 16, 24 hoac 32 byte."
        );
    }
}
```

#### File: `SecurityDecryptorTest.java`

```java
package com.quickpay.security;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.NullAndEmptySource;
import org.junit.jupiter.params.provider.ValueSource;

import javax.crypto.Cipher;
import javax.crypto.SecretKey;
import javax.crypto.spec.GCMParameterSpec;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;
import java.security.SecureRandom;
import java.util.Base64;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;

class SecurityDecryptorTest {

    private static final String SECRET_KEY = Base64.getEncoder().encodeToString(
            "12345678901234567890123456789012"
                    .getBytes(StandardCharsets.UTF_8)
    );

    private static final String WRONG_SECRET_KEY = Base64.getEncoder().encodeToString(
            "abcdefghijklmnopqrstuvxyz123456789"
                    .substring(0, 32)
                    .getBytes(StandardCharsets.UTF_8)
    );

    private SecurityDecryptor securityDecryptor;

    @BeforeEach
    void setUp() {
        securityDecryptor = new SecurityDecryptor();
    }

    @Test
    void decrypt_shouldReturnOriginalPassword_whenInputIsValid()
            throws Exception {

        String originalPassword = "DbPassword@2026";
        String encryptedPassword = encryptForTest(
                originalPassword,
                SECRET_KEY
        );

        String actualPassword = securityDecryptor.decrypt(
                encryptedPassword,
                SECRET_KEY
        );

        assertEquals(originalPassword, actualPassword);
    }

    @ParameterizedTest
    @NullAndEmptySource
    @ValueSource(strings = {"   "})
    void decrypt_shouldThrowDecryptionException_whenEncryptedPasswordIsBlank(
            String encryptedPassword
    ) {
        assertThrows(
                DecryptionException.class,
                () -> securityDecryptor.decrypt(encryptedPassword, SECRET_KEY)
        );
    }

    @ParameterizedTest
    @NullAndEmptySource
    @ValueSource(strings = {"   "})
    void decrypt_shouldThrowDecryptionException_whenSecretKeyIsBlank(
            String secretKey
    ) {
        String encryptedPassword = "AAECAwQFBgcICQoLDA0ODw==";

        assertThrows(
                DecryptionException.class,
                () -> securityDecryptor.decrypt(encryptedPassword, secretKey)
        );
    }

    @Test
    void decrypt_shouldThrowDecryptionException_whenSecretKeyIsWrong()
            throws Exception {

        String encryptedPassword = encryptForTest(
                "DbPassword@2026",
                SECRET_KEY
        );

        assertThrows(
                DecryptionException.class,
                () -> securityDecryptor.decrypt(
                        encryptedPassword,
                        WRONG_SECRET_KEY
                )
        );
    }

    @Test
    void decrypt_shouldThrowDecryptionException_whenEncryptedPasswordIsNotBase64() {
        assertThrows(
                DecryptionException.class,
                () -> securityDecryptor.decrypt(
                        "khong-phai-base64***",
                        SECRET_KEY
                )
        );
    }

    @Test
    void decrypt_shouldThrowDecryptionException_whenPayloadWasModified()
            throws Exception {

        String encryptedPassword = encryptForTest(
                "DbPassword@2026",
                SECRET_KEY
        );

        byte[] modifiedPayload = Base64.getDecoder().decode(encryptedPassword);
        modifiedPayload[modifiedPayload.length - 1] ^= 1;

        String modifiedEncryptedPassword =
                Base64.getEncoder().encodeToString(modifiedPayload);

        assertThrows(
                DecryptionException.class,
                () -> securityDecryptor.decrypt(
                        modifiedEncryptedPassword,
                        SECRET_KEY
                )
        );
    }

    private String encryptForTest(String plaintext, String base64SecretKey)
            throws Exception {

        byte[] keyBytes = Base64.getDecoder().decode(base64SecretKey);
        SecretKey secretKey = new SecretKeySpec(keyBytes, "AES");

        byte[] iv = new byte[12];
        new SecureRandom().nextBytes(iv);

        Cipher cipher = Cipher.getInstance("AES/GCM/NoPadding");
        cipher.init(
                Cipher.ENCRYPT_MODE,
                secretKey,
                new GCMParameterSpec(128, iv)
        );

        byte[] ciphertextWithTag = cipher.doFinal(
                plaintext.getBytes(StandardCharsets.UTF_8)
        );

        byte[] payload = new byte[iv.length + ciphertextWithTag.length];

        System.arraycopy(iv, 0, payload, 0, iv.length);
        System.arraycopy(
                ciphertextWithTag,
                0,
                payload,
                iv.length,
                ciphertextWithTag.length
        );

        return Base64.getEncoder().encodeToString(payload);
    }
}
```

## 4. Kiểm tra yêu cầu và kết quả

| Tình huống | Cách xử lý |
|---|---|
| `encryptedPassword` null, rỗng hoặc chỉ có khoảng trắng | Ném `DecryptionException` trước khi giải mã. |
| `secretKey` null, rỗng hoặc chỉ có khoảng trắng | Ném `DecryptionException` trước khi giải mã. |
| Chuỗi Base64 lỗi | Bắt `IllegalArgumentException`, chuyển thành `DecryptionException`. |
| Payload ngắn hơn IV và GCM tag | Ném `DecryptionException`, không gọi giải mã. |
| Key AES sai độ dài | Ném `DecryptionException` sau khi kiểm tra 16/24/32 byte. |
| Key đúng độ dài nhưng không đúng khóa | Bắt `BadPaddingException`/lỗi xác thực GCM và ném `DecryptionException`. |
| Dữ liệu mã hóa bị thay đổi | GCM phát hiện sai authentication tag, ném `DecryptionException`. |
| Lỗi hệ thống từ crypto provider | Ghi log mức `SEVERE`, ném `DecryptionException` kèm nguyên nhân nội bộ. |

## 5. Kết luận

Quy trình prompt đã kết hợp yêu cầu sinh code, kịch bản What-if và kiểm thử JUnit 5. Mã nguồn dùng AES-GCM, không rò rỉ dữ liệu nhạy cảm qua log, kiểm soát lỗi đầu vào và bảo đảm các trường hợp sai key hoặc dữ liệu bị thay đổi đều bị chặn bằng `DecryptionException`.
