# 🛡️ Block Software Installation Using Group Policy Editor (SRP)

Software Restriction Policies (SRP) is a Windows security feature that allows administrators to control which applications and executable files can run on a computer. By configuring SRP through the Local Group Policy Editor, we can set **Disallowed** as the default security level, create a `C:\` path rule with the **Basic User** security level, and add a separate rule to block Microsoft Store. This guide walks through the complete configuration, explains the purpose of each rule, and shows the final SRP structure so you can verify the settings after applying the policy.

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

> ⚠️ **Important:** Do not stop here. With **Disallowed** as the default, programs need a matching rule to run. The next step adds a `C:\` path rule with **Basic User** security level.

---

## 3. 🛡️ Set the `C:\` Path Rule to Basic User

Because **Disallowed** is now the default security level, programs matching the `C:\` path rule need an explicit rule to run. Set this rule to **Basic User** so matching programs run with restricted standard-user privileges.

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
Basic User
```

5. Click **Apply** → **OK**.

### ✅ Result

Programs matching the `C:\` path rule are configured to run with the restricted **Basic User** security level rather than **Unrestricted** privileges.

> ⚠️ **Important limitation:** Basic User is not a guaranteed blocker for every `.exe` installer. It can prevent installers that require administrative privileges from making system-wide changes, but some installers support per-user installation and may still run or install. Some existing applications may also require elevated privileges or behave differently under Basic User. Test important applications and installer types after applying the policy.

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
    │   └── Security Level: Basic User
    │
    └── %ProgramFiles%\WindowsApps\Microsoft.WindowsStore*
        └── Security Level: Disallowed
```

### 🎯 Expected Result

- Executable files without an allowed rule are blocked by the default **Disallowed** security level.
- Programs matching the `C:\` path rule run with the **Basic User** security level (restricted standard-user privileges).
- Basic User may prevent installers requiring administrator privileges from making system-wide changes, but it does **not** guarantee that all `.exe` installers are blocked; per-user installers may still run or install.
- Some existing applications may require elevated privileges and could be affected by the Basic User setting, so test them after applying the policy.
- Microsoft Store is targeted by the separate **Disallowed** path rule.
- The configured policy takes effect after Group Policy is refreshed; a sign-out or restart may be required.

> 💡 **Final check:** Reopen **Software Restriction Policies → Security Levels** and **Additional Rules**. Confirm that **Disallowed** is the default level, the `C:\` path rule is set to **Basic User**, and the Microsoft Store path rule is set to **Disallowed**. Then test your existing applications and the installer types you want to restrict.

---

## ❤️ Support My Work

If this guide was helpful, please **subscribe to my YouTube channel, Techno Snag**, for more Windows tutorials and technical content.

📺 **YouTube:** https://www.youtube.com/@TechnoSnag

⭐ If you find this project useful, please visit my GitHub repository and give it a **Star**. Your support motivates me to create and share more useful resources.

🔗 **GitHub Repository:** https://github.com/alamimran613/TechnoSnag
