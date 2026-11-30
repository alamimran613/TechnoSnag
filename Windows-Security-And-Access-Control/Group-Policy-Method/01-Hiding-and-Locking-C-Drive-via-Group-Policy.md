# 🖥️ Windows 10/11 Pro: Step-by-Step Guide to Hiding and Locking the C: Drive Using Group Policy

## 📌 Purpose

This document covers the **Group Policy-only** configuration for Windows 10/11 Pro editions. If you're using a non-Pro edition (such as Windows Home), refer to the [**Registry Method Process**](../Registry-Method/01-Hiding-and-Locking-C-Drive-via-Registry.md) instead.

### Objectives

- Hide the `C:` drive from the user in File Explorer.
- Prevent the user from opening/accessing `C:` through Explorer/Run.

### Example Image: Group Policy Location

The screenshot below shows the location of the Group Policy setting used to hide and restrict access to the C: drive. 

![C-Drive-Hide-and-Lock-Location-Group-Policy](../sample-screenshots/C-Drive-Hide-and-Lock-Location-Group-Policy.png)

---

## 1. 🔒 Hide the C: Drive

### Policy Location

Open Group Policy Editor:

```text
Win + R → gpedit.msc
```

Navigate to:

```text
User Configuration
└── Administrative Templates
    └── Windows Components
        └── File Explorer
```

Find:

```text
Hide these specified drives in My Computer
```

### Configure

1.  Double-click the policy.
2.  Select **Enabled**.
3.  Under **Options**, select:

```text
Restrict C drive only
```

4.  Click **Apply** → **OK**.

### Result

`C:` is hidden from **This PC/File Explorer**.

---

## 2. 🚫 Prevent Access to the C: Drive

Hiding a drive does not by itself prevent every attempt to access it.
Configure the access restriction as well.

### Policy Location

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

### Configure

1.  Double-click the policy.
2.  Select **Enabled**.
3.  Under **Options**, select:

```text
Restrict C drive only
```

4.  Click **Apply** → **OK**.

### Result

The user is prevented from normally browsing the restricted `C:` drive
through Explorer/Run.

Examples:

```text
C:\Windows
C:\Program Files
```

are restricted for the user.

> ℹ️ This policy restricts user-facing Explorer/Run access. Windows and
> installed applications can still internally access `C:`, which is
> required for normal operation.

---

⭐ If this guide was helpful, consider sharing it with others learning Windows administration.
