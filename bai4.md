# 🔐 BÀI 4 – CROSS-FIELD VALIDATION (MẬT KHẨU KHỚP NHAU)

---

# 📌 PHẦN 1 – PHÂN TÍCH & ĐỀ XUẤT GIẢI PHÁP

## 🎯 1. Input / Output

### ✅ Input

DTO đăng ký:

```java
username
password
confirmPassword
```

### ❗ Trường hợp dữ liệu

| password | confirmPassword | Kết quả        |
| -------- | --------------- | -------------- |
| "123456" | "123456"        | ✅ Hợp lệ       |
| "123456" | "654321"        | ❌ Không khớp   |
| null     | null            | ❌ Không hợp lệ |
| "123456" | null            | ❌ Không hợp lệ |

---

### ✅ Output

| Trường hợp   | Kết quả            |
| ------------ | ------------------ |
| Hợp lệ       | Cho phép đăng ký   |
| Không hợp lệ | Trả lỗi validation |

---

## ⚠️ 2. Bản chất bài toán

👉 Đây là **Cross-field validation**
→ Không thể xử lý bằng annotation từng field (`@NotBlank`, `@Size`, ...)

---

## 🛠️ 3. Hai giải pháp

---

### ❌ Giải pháp 1 – Xử lý thủ công (Controller / Service)

```java
if (!password.equals(confirmPassword)) {
    // báo lỗi
}
```

#### ⚠️ Nhược điểm:

* Dễ gây `NullPointerException` nếu password = null
* Logic nằm trong Controller → **vi phạm Clean Code**
* Không tái sử dụng được

---

### ✅ Giải pháp 2 – Class-level Custom Validation

Tạo annotation:

```java
@PasswordMatches
```

Gắn lên DTO:

```java
@PasswordMatches
public class RegisterDto { ... }
```

#### ✔️ Ưu điểm:

* Tách biệt logic validation
* Tái sử dụng
* Đúng chuẩn JSR 380
* Clean code

---

# 📊 PHẦN 2 – SO SÁNH & LỰA CHỌN

| Tiêu chí               | Giải pháp 1 (if-else) | Giải pháp 2 (Custom Annotation) |
| ---------------------- | --------------------- | ------------------------------- |
| Boilerplate code       | Nhiều                 | Ít                              |
| Tái sử dụng            | ❌ Không               | ✅ Có                            |
| Separation of Concerns | ❌ Vi phạm             | ✅ Tuân thủ                      |
| Dễ bảo trì             | ❌ Thấp                | ✅ Cao                           |
| Chuẩn JSR 380          | ❌ Không               | ✅ Có                            |

---

## 🏁 Kết luận

👉 Chọn: **Class-level Custom Validation**

---

# 🚀 PHẦN 3 – TRIỂN KHAI

---

## ✅ 1. Tạo Annotation

```java
import jakarta.validation.Constraint;
import jakarta.validation.Payload;

import java.lang.annotation.*;

@Documented
@Constraint(validatedBy = PasswordMatchesValidator.class)
@Target({ ElementType.TYPE })
@Retention(RetentionPolicy.RUNTIME)
public @interface PasswordMatches {

    String message() default "Mật khẩu và xác nhận mật khẩu không khớp";

    Class<?>[] groups() default {};

    Class<? extends Payload>[] payload() default {};
}
```

---

## ✅ 2. Tạo Validator (Class-level)

```java
import jakarta.validation.ConstraintValidator;
import jakarta.validation.ConstraintValidatorContext;

public class PasswordMatchesValidator
        implements ConstraintValidator<PasswordMatches, RegisterDto> {

    @Override
    public boolean isValid(RegisterDto dto, ConstraintValidatorContext context) {

        // ✅ tránh null object
        if (dto == null) {
            return true;
        }

        String password = dto.getPassword();
        String confirmPassword = dto.getConfirmPassword();

        // ❗ tránh NullPointerException
        if (password == null || confirmPassword == null) {
            return false;
        }

        return password.equals(confirmPassword);
    }
}
```

---

## ✅ 3. DTO áp dụng

```java
import jakarta.validation.constraints.NotBlank;

@PasswordMatches
public class RegisterDto {

    @NotBlank(message = "Username không được để trống")
    private String username;

    @NotBlank(message = "Password không được để trống")
    private String password;

    @NotBlank(message = "Confirm Password không được để trống")
    private String confirmPassword;

    // getters, setters
}
```

---

## 🔥 (Optional – nâng cao) Gắn lỗi vào field confirmPassword

```java
context.disableDefaultConstraintViolation();
context.buildConstraintViolationWithTemplate("Mật khẩu không khớp")
       .addPropertyNode("confirmPassword")
       .addConstraintViolation();
```

---

## 🔄 Luồng xử lý

1. Client gửi form
2. Field-level validate (`@NotBlank`)
3. Class-level validate (`@PasswordMatches`)
4. Nếu lỗi → trả message
5. Nếu hợp lệ → xử lý tiếp

---

## 🧪 Test kết quả

| Input                         | Kết quả |
| ----------------------------- | ------- |
| pass = "123", confirm = "123" | ✅       |
| pass = "123", confirm = "456" | ❌       |
| pass = null                   | ❌       |
| confirm = null                | ❌       |

---

## 🏁 Kết luận

* ✔️ Áp dụng class-level validation cho bài toán nhiều field
* ✔️ Tránh NullPointerException
* ✔️ Code sạch, đúng chuẩn, dễ mở rộng

---
