# 🛡️ Block Software Installation Using Group Policy Editor (SRP)

Software Restriction Policies (SRP) is a Windows security feature that allows administrators to control which applications and executable files can run on a computer. By configuring SRP through the Local Group Policy Editor, we can set **Disallowed** as the default security level, create an exception for applications located under `C:\`, and add a separate rule to block Microsoft Store. This guide walks through the complete configuration, explains the purpose of each rule, and shows the final SRP structure so you can verify the settings after applying the policy.

> ⚠️ **Windows Edition Requirement:** This tutorial requires **Windows 10/11 Pro, Enterprise, or Education edition**. The Local Group Policy Editor (`gpedit.msc`) is not available by default in Windows Home edition.

---

## 1. 🛑 Create Software Restriction Policies

For `.exe` installers and portable applications, use **Software Restriction Policies (SRP)**.

### 📍 Open the Policy Editor

1. Press `Win + R` to open the Run dialog.
2. Type the following command and press **Enter**:

```text
gpedit.msc
```

### 📂 Navigate to Software Restriction Policies

Go to:

```text
Computer Configuration
└── Windows Settings
    └── Security Settings
        └── Software Restriction Policies
```

### ➕ Create a New SRP Policy

If no SRP policy exists:

1. Right-click **Software Restriction Policies**.
2. Select **New Software Restriction Policies**.

---

## 2. ⛔ Set Disallowed as the Default Security Level

Inside **Software Restriction Policies**, open:

```text
Software Restriction Policies
└── Security Levels
```

You will see the following security levels:

```text
Disallowed
Basic User
Unrestricted
```

### ⚙️ Set the Default Level

1. Right-click **Disallowed**.
2. Select **Set as Default**.

### ✅ Result

The default behavior becomes:

```text
Executable without an allowed rule
              ↓
           BLOCKED
```

> ⚠️ **Important:** Do not stop here. Without an appropriate `C:\` **Unrestricted** rule, existing Windows applications can also be blocked.

---

## 3. ✅ Allow Applications Under `C:\`

Because **Disallowed** is now the default security level, applications located under `C:\` need an explicit **Unrestricted** path rule to continue running.

### 📍 Open Additional Rules

Navigate to:

```text
Computer Configuration
└── Windows Settings
    └── Security Settings
        └── Software Restriction Policies
            └── Additional Rules
```

### ➕ Create the Path Rule

1. Right-click **Additional Rules**.
2. Select **New Path Rule...**.
3. In the **Path** field, enter:

```text
C:\
```

4. Set **Security level** to:

```text
Unrestricted
```

5. Click **Apply** → **OK**.

### ✅ Result

Applications and Windows executables located under `C:\` can continue to run.

---

## 4. 🏪 Block Microsoft Store

A separate SRP path rule is used to block Microsoft Store.

### 📂 Open Additional Rules

Navigate to:

```text
Software Restriction Policies
└── Additional Rules
```

1. Right-click **Additional Rules**.
2. Select **New Path Rule...**.

### 🚫 Create the Microsoft Store Block Rule

In the **Path** field, enter:

```text
%ProgramFiles%\WindowsApps\Microsoft.WindowsStore*
```

### ⚙️ Set the Security Level

Set **Security level** to:

```text
Disallowed
```

Then click **Apply** → **OK**.

### 🔎 Verify the Rule

The rule should appear conceptually as:

```text
Path:
%ProgramFiles%\WindowsApps\Microsoft.WindowsStore*

Security Level:
Disallowed
```

---

## 5. 🔄 Apply Group Policy

After creating the rules, apply the updated Group Policy.

1. Open **Command Prompt as Administrator**.
2. Run:

```cmd
gpupdate /force
```

3. Wait for Group Policy processing to complete.
4. If necessary, sign out and sign back in, or restart the computer.

---

## 6. 📋 Final SRP Configuration

After completing all the steps, the Software Restriction Policies configuration should look like this:

### 🔐 Security Levels

```text
Software Restriction Policies
└── Security Levels
    ├── Disallowed (Default)
    ├── Basic User
    └── Unrestricted
```

### 📂 Additional Rules

```text
Software Restriction Policies
└── Additional Rules
    ├── C:\
    │   └── Security Level: Unrestricted
    │
    └── %ProgramFiles%\WindowsApps\Microsoft.WindowsStore*
        └── Security Level: Disallowed
```

### 🎯 Expected Result

- Executable files without an allowed rule are blocked by the default **Disallowed** security level.
- Applications and Windows executables located under `C:\` can continue to run because of the **Unrestricted** path rule.
- Microsoft Store is targeted by the separate **Disallowed** path rule.
- The configured policy takes effect after Group Policy is refreshed; a sign-out or restart may be required.

> 💡 **Final check:** Reopen **Software Restriction Policies → Security Levels** and **Additional Rules** to confirm that the default level and both path rules match the structures shown above.

---

## ❤️ Support My Work

If this guide was helpful, please **subscribe to my YouTube channel, Techno Snag**, for more Windows tutorials and technical content.

📺 **YouTube:** https://www.youtube.com/@TechnoSnag

⭐ If you find this project useful, please visit my GitHub repository and give it a **Star**. Your support motivates me to create and share more useful resources.

🔗 **GitHub Repository:** https://github.com/alamimran613/TechnoSnag
