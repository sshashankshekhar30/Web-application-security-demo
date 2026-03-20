# Web-application-security-demo
Web Application Security Demo. I will give ALERT for successive 3 failed login attempts, Tracks Attacks (COUNTER), do Debugging (Logging). 

Perfect — now we’ll build a **real Spring Boot project** that does exactly this:

✅ Tracks failed logins
✅ Triggers alert after 3 attempts
✅ Logs errors

You can literally copy this into your project and run it.

---

# 🧱 1. Project Structure

```
src/main/java/com/example/securitydemo/
│
├── controller/
│   └── AuthController.java
│
├── service/
│   └── AuthService.java
│
├── util/
│   └── AlertService.java
│
└── SecurityDemoApplication.java
```

---

# ⚙️ 2. Main Application

```java
package com.example.securitydemo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class SecurityDemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(SecurityDemoApplication.class, args);
    }
}
```

---

# 🔐 3. AuthController (API Layer)

```java
package com.example.securitydemo.controller;

import com.example.securitydemo.service.AuthService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/auth")
public class AuthController {

    @Autowired
    private AuthService authService;

    @PostMapping("/login")
    public String login(@RequestParam String username, @RequestParam String password) {
        return authService.login(username, password);
    }
}
```

---

# 🧠 4. AuthService (Core Logic)

👉 This is where **security happens**

```java
package com.example.securitydemo.service;

import com.example.securitydemo.util.AlertService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import java.util.HashMap;
import java.util.Map;

@Service
public class AuthService {

    private Map<String, Integer> failedAttempts = new HashMap<>();

    @Autowired
    private AlertService alertService;

    public String login(String username, String password) {

        String correctPassword = "12345"; // demo only

        try {
            if (!password.equals(correctPassword)) {

                // increase failed attempts
                failedAttempts.put(username, failedAttempts.getOrDefault(username, 0) + 1);

                System.out.println("❌ Login failed for: " + username);

                // check threshold
                if (failedAttempts.get(username) >= 3) {
                    alertService.sendAlert(username);
                }

                return "Login Failed";
            }

            // reset on success
            failedAttempts.put(username, 0);

            return "Login Successful";

        } catch (Exception e) {
            alertService.logError(e);
            return "Error occurred";
        }
    }
}
```

---

# 🚨 5. AlertService (Alert + Logging)

```java
package com.example.securitydemo.util;

import org.springframework.stereotype.Component;

@Component
public class AlertService {

    // ALERT when too many failed logins
    public void sendAlert(String username) {
        System.out.println("🚨 ALERT: Too many failed login attempts for user: " + username);
        
        // In real startup:
        // send email / Slack / SMS
    }

    // ERROR logging
    public void logError(Exception e) {
        System.out.println("⚠️ ERROR: " + e.getMessage());
    }
}
```

---

# ▶️ 6. How to Run & Test

### Step 1: Run Spring Boot

```
mvn spring-boot:run
```

---

### Step 2: Test API (Postman / Browser)

```
POST http://localhost:8080/auth/login?username=admin&password=wrong
```

---

### Step 3: Try 3 times

You’ll see:

```
❌ Login failed for: admin
❌ Login failed for: admin
❌ Login failed for: admin
🚨 ALERT: Too many failed login attempts for user: admin
```

---

# 🎯 What You Just Built (IMPORTANT)

You can now confidently say:

> “Implemented brute-force attack detection with alerting mechanism using Spring Boot, including error logging and threshold-based security control.”

---

# 🔥 Bonus (If You Want to Level Up)

Add this later (not required now):

### ✅ Lock account after 3 attempts

```java
if (failedAttempts.get(username) >= 3) {
    return "Account Locked!";
}
```

---

### ✅ Replace hardcoded password with DB (ORM)

Use Spring Data JPA:

```java
userRepository.findByUsername(username);
```

---

# 🧠 Final Simple Understanding

You built:

* 🔢 Counter → tracks attacks
* 🚨 Alert → detects suspicious activity
* 📜 Logging → helps debugging

👉 This is **real security engineering**, not theory.

---

# 🚀 Next Step (If you want)

I can help you build:

* ✅ JWT authentication security
* ✅ Role-based access (Admin/User)
* ✅ SQL Injection prevention using JPA
* ✅ Full GitHub-ready project (for job)

Just say:
👉 “Next project” or “Make it production level”
