# 🛡️ Windows 10/11 Pro: Configure User-Specific Restrictions with MMC

> **A complete step-by-step guide to hide and restrict the C: drive, control software execution, and block Microsoft Store for one selected local user.**

## 📌 Overview

This guide explains how to configure **user-specific Local Group Policy settings** through the Microsoft Management Console (**MMC**) on **Windows 10 Pro and Windows 11 Pro**. Instead of configuring the policies through the standard `gpedit.msc` console, we will add the **Group Policy Object Editor** snap-in to MMC and target a specific local account.

In this walkthrough, the example account is named `test_user`. You can replace this with your own desired local username. The goal is to apply the restrictions to that selected Standard User while keeping the Administrator account outside the scope of this user-targeted policy.

### 🎯 What we will configure

- 🔒 Hide the `C:` drive in File Explorer.
- 🚫 Prevent normal Explorer/Run access to the `C:` drive.
- 🛡️ Configure Software Restriction Policies (SRP) for the selected user.
- 📁 Add a `C:\` path rule with the **Basic User** security level so existing applications on the system drive can continue to run with restricted privileges.
- ⛔ Set **Disallowed** as the default SRP security level to restrict executable files that do not match an allowed rule.
- 🏪 Add a separate SRP path rule to target Microsoft Store.
- 🧪 Apply and test the settings using `test_user`.

> ⚠️ **Edition requirement:** This procedure is intended for **Windows 10 Pro and Windows 11 Pro**. The Group Policy Object Editor and the relevant Local Group Policy management features are not available by default in Windows Home. The screenshots and policy names may look slightly different between Windows builds.

> ⚠️ **Important:** These are user-level restrictions, not a replacement for proper account security. Keep `test_user` as a **Standard User** and do not share Administrator credentials with that account. A user with administrative rights may be able to change or bypass local restrictions.

---

## 🧭 How the MMC approach works

Normally, when using `gpedit.msc`, you configure settings under the standard Local Group Policy tree. With MMC, we add the **Group Policy Object Editor** snap-in and use **Browse → Users** to select the local account that should receive the policy.

For this guide, the selected policy target is `test_user`.

```text
Administrator signs in
        │
        ▼
Open MMC (mmc)
        │
        ▼
Add Group Policy Object Editor
        │
        ▼
Browse → Users → test_user
        │
        ▼
Configure User Configuration
        │
        ├── Administrative Templates
        │      └── Windows Components
        │             └── File Explorer
        │
        └── Windows Settings
               └── Security Settings
                      └── Software Restriction Policies
```

**Important distinction:** The MMC console is targeted at `test_user`. Therefore, the user-level settings in this console are configured for that selected user. The corresponding policy paths are shown throughout this guide exactly as they appear under the selected user's MMC policy tree.

---

# 👤 Part 1 — Create and prepare the Standard User

## 1. ➕ Create a local user account

First, create the local account that will receive the restrictions.

1. Sign in to Windows using an **Administrator account**.
2. Open **Settings**.
3. Go to **Accounts → Other users** (the wording may vary slightly by Windows version).
4. Select **Add account**.
5. Choose the option to add a user without a Microsoft account, if you want a local account.
6. Create the account with the username:

```text
test_user
```

7. Set a password and complete account creation.

### 🔐 Confirm the account type

After creating the account:

1. Open **Settings → Accounts → Other users**.
2. Select `test_user`.
3. Open **Change account type**.
4. Make sure the account type is **Standard User**, not Administrator.

> 💡 You can use another username instead of `test_user`. In that case, select your actual account in the MMC Browse → Users window later.

## 2. 👤 Sign in to the new account once

Before creating the MMC policy:

1. Sign out of the Administrator account.
2. Sign in to Windows as `test_user`.
3. Allow Windows to finish preparing the new user profile. Complete any first-sign-in prompts.
4. Once the desktop is ready, sign out of `test_user`.
5. Sign back in using the **Administrator account**.

```text
Administrator
    │
    ├── Create test_user as Standard User
    │
    ▼
Sign in as test_user once
    │
    ▼
Wait for the user profile to initialize
    │
    ▼
Sign out
    │
    ▼
Sign in as Administrator
```

This ensures that the local user profile has been created before you select the account in MMC.

---

# 🧰 Part 2 — Create an MMC console for test_user

## 3. 🖥️ Open Microsoft Management Console

While signed in as Administrator:

1. Press `Win + R`.
2. Type:

```text
mmc
```

3. Press **Enter**.
4. If Windows displays a User Account Control prompt, approve it using the Administrator account.

The Microsoft Management Console will open.

## 4. ➕ Add the Group Policy Object Editor snap-in

![MMC Group Policy Object Editor](../sample-screenshots/mmc-window.png)

1. In MMC, open **File → Add/Remove Snap-in...**.
2. Under **Available snap-ins**, select:

```text
Group Policy Object Editor
```

3. Click **Add >**.

### 📷 Add/Remove Snap-in reference

![MMC Group Policy Object Editor snap-in selection](../sample-screenshots/mmc-group-policy.png)

## 5. 🎯 Select the target user

After adding the snap-in, the **Group Policy Object** selection window will appear.

![MMC Group Policy Browse](../sample-screenshots/mmc-browse.png)

1. Click **Browse...**.
2. Open the **Users** tab.
3. Select the local account:

```text
test_user
```

4. Click **OK**.
5. Back in the Group Policy Object window, confirm the selected target.
6. Click **Finish**.
7. Click **OK** in the Add/Remove Snap-in window.

### 📷 Browse and select a local user

![MMC Browse Users tab](../sample-screenshots/mmc-test-user.png)

> 💡 If `test_user` does not appear, confirm that the account has been created and that you have signed in to it at least once so its profile is initialized.

## 6. ✅ Confirm the MMC policy target

The left pane should now show a policy object associated with the selected local user. In this example, the console title/tree may show a name similar to:

```text
Local Computer\test_user Policy
```

Expand the policy object. You should see:

```text
User Configuration
├── Software Settings
├── Windows Settings
└── Administrative Templates
```

All the following user-level settings will be configured inside this selected `test_user` policy object.

---

# 🔒 Part 3 — Hide and restrict access to the C: drive

The C: drive settings are located under **User Configuration → Administrative Templates** in the MMC console targeted at `test_user`.

## 7. 🙈 Hide the C: drive in File Explorer

### 📍 Policy location in MMC

Expand the following path:

```text
Local Computer\test_user Policy
└── User Configuration
    └── Administrative Templates
        └── Windows Components
            └── File Explorer
```

> 📷 The File Explorer policy folder is visible in the MMC screenshot below. The setting list is displayed in the centre pane.

![MMC User Configuration File Explorer policy settings](../sample-screenshots/mmc-user-file-explorer-settings.png)

Find the policy:

```text
Hide these specified drives in My Computer
```

### ⚙️ Configure the policy

1. Double-click **Hide these specified drives in My Computer**.
2. Select **Enabled**.
3. Under **Options**, select:

```text
Restrict C drive only
```

4. Click **Apply**.
5. Click **OK**.

### ✅ Expected result

The `C:` drive will be hidden from **This PC/File Explorer** for the targeted user.

## 8. 🚫 Prevent access to the C: drive

Hiding a drive does not, by itself, prevent every attempt to access it. Configure the second policy as well.

### 📍 Policy location

Remain in:

```text
User Configuration
└── Administrative Templates
    └── Windows Components
        └── File Explorer
```

Find:

```text
Prevent access to drives from My Computer
```

### ⚙️ Configure the policy

1. Double-click **Prevent access to drives from My Computer**.
2. Select **Enabled**.
3. Under **Options**, select:

```text
Restrict C drive only
```

4. Click **Apply**.
5. Click **OK**.

### ✅ Expected result

The selected user is prevented from normally browsing the restricted `C:` drive through Explorer/Run.

Examples of paths restricted by this setting include:

```text
C:\Windows
C:\Program Files
```

> ℹ️ **Scope note:** This policy restricts user-facing access through the supported Windows shell interfaces. It does not make the drive inaccessible to Windows itself or to every application/service. Windows and installed applications still need internal access to `C:` for normal operation.

---

# 🛡️ Part 4 — Configure Software Restriction Policies (SRP)

Now we will configure Software Restriction Policies inside the **same MMC console** and under the **same selected user**.

Unlike the standard computer-wide Group Policy path often shown in tutorials, the MMC console created for `test_user` displays this section under:

```text
User Configuration
└── Windows Settings
    └── Security Settings
        └── Software Restriction Policies
```

### 📷 Software Restriction Policies in the user-targeted MMC console

![Software Restriction Policies under test_user User Configuration](../sample-screenshots/mmc-user-software-restriction-policies.png)

## 9. ➕ Create new Software Restriction Policies

![MMC Software Restriction Policy Create](../sample-screenshots/mmc-srp-create.png)

1. In the left pane, expand **User Configuration**.
2. Expand **Windows Settings**.
3. Expand **Security Settings**.
4. Select **Software Restriction Policies**.
5. If the right pane says **No Software Restriction Policies Defined**, right-click **Software Restriction Policies**.
6. Select:

```text
New Software Restriction Policies
```

The SRP folders will be created, including **Security Levels** and **Additional Rules**.

> ⚠️ If Software Restriction Policies are already defined in this policy object, do not create them again. Review the existing configuration before making changes.

## 10. ⛔ Set Disallowed as the default security level

![MMC Software Restriction Policy Disallow](../sample-screenshots/srp-disallow.png)

After creating SRP, expand:

```text
Software Restriction Policies
└── Security Levels
```

The available security levels include:

```text
Disallowed
Basic User
Unrestricted
```

### ⚙️ Configure the default level

1. Right-click **Disallowed**.
2. Select **Set as Default**.

### ✅ What this means

The default behaviour becomes:

```text
Executable file with no matching rule
                 │
                 ▼
              BLOCKED
```

> ⚠️ **Important:** Do not stop after setting Disallowed as the default. You must create the required path rules in the next steps. Otherwise, legitimate programs may also be blocked for `test_user`.

## 11. 📁 Add a C:\ path rule with Basic User

![MMC Software Restriction Policy Basic User For C:](../sample-screenshots/srp-basic-user-c.png)

Because **Disallowed** is now the default security level, create a path rule for the system drive. This rule sets matching programs to **Basic User**, rather than leaving them at the default Disallowed level.

### 📍 Open Additional Rules

Go to:

```text
User Configuration
└── Windows Settings
    └── Security Settings
        └── Software Restriction Policies
            └── Additional Rules
```

### ➕ Create the C:\ path rule

1. Right-click **Additional Rules**.
2. Select **New Path Rule...**.
3. In the **Path** field, enter:

```text
C:\
```

4. Under **Security level**, select:

```text
Basic User
```

5. Click **Apply**.
6. Click **OK**.

### ✅ Why this rule is added

The `C:\` rule gives matching executable files on the system drive the **Basic User** security level. This is intended to allow existing applications on the system drive to run with restricted privileges while the default SRP level remains **Disallowed**.

> ⚠️ **Important limitation:** `Basic User` is not the same as an unrestricted allow rule, and it is not a guaranteed way to block every software installer. It runs matching programs with restricted privileges. Installers that require administrative privileges may be unable to make system-wide changes, but per-user installers may still run or install. Some existing applications may also require elevated privileges or behave differently. Test important applications after applying this policy.

> ⚠️ **Rule scope:** A `C:\` path rule can match executable files under the system drive. Executables launched from other drives, removable storage, or network locations may not match this rule and can remain blocked by the default **Disallowed** level unless you add suitable rules for them.

## 12. 🏪 Add a Microsoft Store block rule

![MMC Software Restriction Policy Microsoft Store Block](../sample-screenshots/mmc-store-block.png)

Now create a separate, more specific path rule for Microsoft Store.

### 📍 Open Additional Rules

Remain in:

```text
Software Restriction Policies
└── Additional Rules
```

### ➕ Create the Microsoft Store path rule

1. Right-click **Additional Rules**.
2. Select **New Path Rule...**.
3. In the **Path** field, enter:

```text
%ProgramFiles%\WindowsApps\Microsoft.WindowsStore*
```

4. Under **Security level**, select:

```text
Disallowed
```

5. Click **Apply**.
6. Click **OK**.

### 🔎 Verify the rule

The Microsoft Store rule should be listed as:

```text
Path:
%ProgramFiles%\WindowsApps\Microsoft.WindowsStore*

Security Level:
Disallowed
```

The specific Store rule is intended to deny the matching Microsoft Store executable path even though the broader `C:\` path rule is set to **Basic User**.

> ⚠️ **Compatibility note:** Store and packaged-app behaviour can vary by Windows build. Treat this SRP path rule as the configuration used in this guide, then verify the Store is actually blocked on the target Windows installation. If it still opens, do not assume the path rule alone has enforced the restriction; use a supported Store-specific policy for that Windows edition/build.

### **💾 Save the MMC Console**

After completing all configurations, including hiding and locking the `C:` drive, configuring Software Restriction Policies, and blocking Microsoft Store, save the MMC console for future use.

### **📌 Save the Console**

![MMC Software Restriction Policy Microsoft Save](../sample-screenshots/mmc-save.png)

1. In the MMC window, click **File** from the menu bar.
2. Select **Save As...**.
3. Enter a meaningful filename:

   ```
   test_user_policy.msc
   ```

4. Choose a suitable administrator-controlled location, for example:

   ```
   C:\AdminTools\ or Default Location
   ```

5. Click **Save**.

### **🔐 Important Notes**

- Keep the `.msc` file in a secure location where the Standard User cannot modify it.
- You can reopen the saved `.msc` file whenever you need to access the user-specific Group Policy settings.
- Saving the MMC console does not create a backup of the configured Group Policy settings. It saves the MMC console configuration.

**Expected Result:**

Your MMC console is now saved as `test_user_policy.msc`, containing the Group Policy Object Editor targeted at `test_user`.

### ⚠️ Important: An MSC file is not a policy backup

The `.msc` file stores the MMC console configuration, including its snap-in setup and selected target. It is **not a complete backup of the policy settings**.

Deleting the `.msc` file does not automatically remove policies that have already been configured.

---

# 🔄 Part 5 — Apply and verify the configuration

## 13. 🔄 Refresh Group Policy

After configuring the policies in MMC, refresh Group Policy.

1. Open **Command Prompt as Administrator**.
2. Run:

```cmd
gpupdate /force
```

3. Wait for the update to finish.
4. If Windows requests it, sign out and sign back in or restart the computer.

> ℹ️ The SRP console may indicate that a reboot is required after initially creating Software Restriction Policies. Follow the prompt and restart when required.

## 14. 🧪 Test the restrictions using test_user

Sign out of Administrator and sign in as `test_user`.

Check each configured setting:

### 🔒 C: drive checks

- Open **This PC** and confirm that the `C:` drive is hidden.
- Try normal Explorer/Run access to a C: location, such as `C:\Windows`.
- Confirm that access is restricted as expected.

### 🛡️ Software Restriction Policy checks

- Test a program that is already installed and required for daily use.
- Test the installer types you intend to restrict, using safe test files.
- Check that programs from locations without an applicable allowed rule are blocked.
- Confirm that the Microsoft Store does not launch if the Store rule is enforced.

> ⚠️ **Do not test with important production applications first.** Since SRP can affect executable files, validate the configuration with non-critical applications and keep an Administrator account available for recovery.

## 15. 👨‍💻 Confirm the Administrator account remains unaffected

1. Sign out of `test_user`.
2. Sign in using the Administrator account.
3. Check that the Administrator's normal user environment remains available.

Expected targeting concept:

```text
One Windows PC
│
├── Administrator
│      └── Not selected as the target user
│
└── test_user (Standard User)
       ├── C: drive hidden
       ├── C: drive access restricted through Explorer/Run
       ├── Software Restriction Policies configured
       └── Microsoft Store path rule configured
```

> ℹ️ This guide configures a user-targeted policy object through MMC. Always verify the actual result on your Windows build and with the accounts on your PC.

---

# 📋 Final Configuration Checklist

Use this checklist to review the completed configuration.

## 👤 User account

✅ Local account `test_user` created.  
✅ Account type confirmed as **Standard User**.  
✅ Signed in once to initialize the user profile.  
✅ Signed back in as Administrator before creating the MMC console.  

## 🧰 MMC console

✅ MMC opened using `mmc`.  
✅ Group Policy Object Editor snap✅in added.  
✅ **Browse → Users** selected.  
✅ `test_user` selected as the target.  
✅ User Configuration is visible in the selected policy tree.  

## 🔒 C: drive restrictions

✅ **Hide these specified drives in My Computer** = Enabled.  
✅ Option = **Restrict C drive only**.  
✅ **Prevent access to drives from My Computer** = Enabled.  
✅ Option = **Restrict C drive only**.  

## 🛡️ Software Restriction Policies

✅ Software Restriction Policies created under the selected user's **User Configuration**.  
✅ **Disallowed** set as the default security level.  
✅ `C:\` path rule added with **Basic User**.  
✅ `%ProgramFiles%\WindowsApps\Microsoft.WindowsStore*` path rule added with **Disallowed**.  
✅ Existing applications and required installers tested.  

## 🔄 Apply and test

✅ `gpupdate /force` executed.  
✅ Signed in as `test_user` and tested the restrictions.  
✅ Signed in as Administrator and checked the normal environment. 
✅ MMC console saved as `test_user_policy.msc`.  
✅ Saved MMC file kept in an Administrator-controlled location.  

---

# ⚠️ Important Notes

1. **MMC is a management console:** MMC itself does not create restrictions. The Group Policy Object Editor snap-in and the settings configured inside it determine what changes.
2. **Target the correct user:** Always confirm that the Group Policy Object Editor is pointed to the intended local user through **Browse → Users**.
3. **Keep the account standard:** The target account should not have Administrator privileges.
4. **SRP can affect legitimate software:** A default **Disallowed** security level can block programs that do not match a suitable rule. Test required applications before relying on the configuration.
5. **Basic User is not a universal installer blocker:** It restricts the privileges of matching programs, but does not guarantee that every per-user or non-elevated installer will be prevented from installing.
6. **The Store rule must be tested:** Windows packaged-app behaviour can differ across builds. Confirm that Microsoft Store is actually blocked on the target system.
7. **An MSC file is not a policy backup:** Saving or deleting the console file does not export or remove the configured policy settings.
8. **Recovery:** Keep a separate Administrator account available so you can review or change the configuration if a required application is blocked.

---

## ❤️ Support My Work

If this guide was helpful, subscribe to **Techno Snag** for more Windows tutorials and technical content.

📺 **YouTube:** https://www.youtube.com/@TechnoSnag

⭐ If you find this project useful, visit the GitHub repository and give it a **Star**. Your support motivates me to create and share more useful resources.

🔗 **GitHub Repository:** https://github.com/alamimran613/TechnoSnag
