# os.system.come

**A Windows System Management Library for COME**

`os.system.come` is an official library of the COME programming language, designed to provide deeper access to the Windows operating system through a collection of system-level functions and utilities.

It enables developers to retrieve system information, manage files and processes, interact with Windows services, configure network settings, access system configurations, and perform various operating system operations directly from COME applications.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Getting Started](#getting-started)
- [Available Modules](#available-modules)
- [Function Reference](#function-reference)
- [Examples](#examples)
- [Administrative Privileges](#administrative-privileges)
- [Security Considerations](#security-considerations)
- [Platform Compatibility](#platform-compatibility)
- [Limitations](#limitations)
- [Official Status](#official-status)

---

## Overview

`os.system.come` provides an interface between COME applications and the Windows operating system.

The library is designed to simplify system-level operations by providing reusable functions that interact with native Windows utilities, command-line interfaces, PowerShell, the Windows Registry, and other operating system components.

Instead of manually writing multiple system commands, developers can use the library's built-in functions to perform common system management operations through a consistent COME interface.

### Design Objectives

- **System Accessibility:** Provide convenient access to operating system information and functionality.
- **Simplified Operations:** Abstract common Windows system commands into reusable functions.
- **Native Integration:** Utilize existing Windows utilities and system components.
- **Developer Productivity:** Reduce repetitive system-level implementation.
- **Extensibility:** Provide a foundation for applications that require deeper operating system interaction.

---

## Key Features

| Feature | Description |
|---|---|
| System Information | Retrieve operating system and hardware information. |
| Environment Variables | Read and modify environment variables. |
| Windows Registry | Read, create, modify, and delete registry values. |
| File System | Manage files, directories, and file properties. |
| Process Management | Retrieve process information and manage running processes. |
| Windows Services | Inspect, start, stop, and restart services. |
| Network Management | Retrieve network configurations and perform network operations. |
| Hardware Information | Access CPU, GPU, memory, monitor, and drive information. |
| Power Management | Control shutdown, restart, sleep, and hibernation operations. |
| Display Management | Retrieve and modify display resolution. |
| Clipboard Access | Read and write clipboard content. |
| Windows Security | Interact with Windows Defender and Firewall configurations. |
| Scheduled Tasks | Create, manage, execute, and remove scheduled tasks. |
| Event Logs | Retrieve, write, and manage Windows event logs. |
| System Configuration | Access regional, language, timezone, and other system settings. |
| WMI Queries | Retrieve Windows management information through WMI. |

---

## Requirements

The following components are required:

- **Operating System:** Microsoft Windows.
- **Programming Language:** COME.
- **COME Runtime:** A compatible COME installation.
- **Command-Line Environment:** Windows Command Prompt.
- **PowerShell:** Required for several system operations.
- **Windows Utilities:** Certain functions depend on utilities such as WMIC, REG, SC, NETSH, DISM, and SCHTASKS.

Some operations may require elevated administrative privileges.

---

## Installation

Place `os.system.come` inside your project's source directory or an accessible library directory.

Import the library using COME's `own` statement:

```come
own "os.system.come"
```

After importing, its functions become available to your application.

---

## Getting Started

The following example demonstrates how to retrieve basic operating system information.

```come
own "os.system.come"

info = os_info()

println "Operating System: " + info.name
println "Architecture: " + info.arch
println "Computer Name: " + info.computer_name
println "Username: " + info.user_name
println "Processor Count: " + to_string(info.processor_count)
println "Total Memory: " + to_string(info.total_memory_mb) + " MB"
```

The `os_info()` function returns a structure containing general operating system information.

---

## Available Modules

The library provides functionality across several operating system components.

### 1. System Information

Retrieve information about the operating system, hardware, and current environment.

Supported operations include:

- Operating system identification.
- Windows version and build information.
- CPU information.
- GPU information.
- Physical memory information.
- Monitor information.
- System uptime.
- Active power scheme.
- System directories.
- Installed programs.
- Windows hotfix information.

### 2. Environment & Registry

Interact with Windows environment variables and registry entries.

Supported operations include:

- Retrieve environment variables.
- Modify environment variables.
- Expand environment strings.
- Read registry values.
- Create or modify registry values.
- Delete registry values.
- Check administrative privileges.

### 3. File System Management

Perform common file and directory operations.

Supported operations include:

- List directory contents.
- Create and remove directories.
- Copy, move, and delete files.
- Check file existence.
- Retrieve file size and timestamps.
- Read and write text files.
- Retrieve file properties and version information.
- Access special Windows folders.
- Create Windows shortcuts.

### 4. Process Management

Retrieve information about running processes and perform process management operations.

Supported operations include:

- List running processes.
- Retrieve individual process information.
- Terminate processes.
- Launch external programs.
- Execute system commands.
- Launch commands with elevated privileges.

### 5. Windows Services

Interact with Windows services.

Supported operations include:

- List available services.
- Retrieve service status.
- Start services.
- Stop services.
- Restart services.

### 6. Network Management

Retrieve network configuration information and perform basic network operations.

Supported operations include:

- Retrieve IP configuration.
- List network adapters.
- Retrieve DNS server information.
- Perform ping operations.
- Flush the DNS resolver cache.

### 7. Power & Session Management

Manage Windows power states and user sessions.

Supported operations include:

- Shut down the computer.
- Restart the computer.
- Log off the current session.
- Lock the workstation.
- Enter sleep mode.
- Hibernate the system.
- Retrieve active power configuration.

### 8. Display & Desktop

Interact with display configuration and the Windows desktop environment.

Supported operations include:

- Retrieve monitor information.
- Retrieve screen resolution.
- Change screen resolution.
- Read and modify clipboard content.
- Open files using their default applications.
- Open directories through Windows Explorer.
- Launch Command Prompt.
- Launch PowerShell.

### 9. Windows Security

Access selected Windows security components.

Supported operations include:

- Retrieve Windows Defender status.
- Initiate antivirus scans.
- Retrieve firewall status.
- Enable or disable firewall profiles.
- Create firewall rules.
- Remove firewall rules.

### 10. System Configuration

Manage selected Windows configuration settings.

Supported operations include:

- Retrieve and modify timezone settings.
- List available timezones.
- Retrieve system locale.
- Modify system locale.
- Retrieve keyboard layouts.
- Add or remove keyboard layouts.
- Retrieve Windows features.
- Enable or disable Windows features.
- Retrieve installed updates.
- Install available Windows updates.

### 11. Scheduled Tasks

Interact with the Windows Task Scheduler.

Supported operations include:

- List scheduled tasks.
- Create scheduled tasks.
- Delete scheduled tasks.
- Execute scheduled tasks.
- End running scheduled tasks.

### 12. Event Logs & WMI

Access Windows diagnostic and management information.

Supported operations include:

- Retrieve system event logs.
- Retrieve application event logs.
- Retrieve security event logs.
- Write Windows event logs.
- Create event sources.
- Execute WMI class queries.
- Execute custom WMI queries.

---

## Function Reference

The following functions are currently implemented in `os.system.come`.

### System Information

| Function | Description |
|---|---|
| `os_info()` | Retrieve general operating system information. |
| `get_windows_version()` | Retrieve Windows version information. |
| `get_cpu_info()` | Retrieve CPU information. |
| `get_gpu_info()` | Retrieve GPU information. |
| `get_monitor_info()` | Retrieve monitor information. |
| `get_total_memory_mb()` | Retrieve total physical memory in MB. |
| `get_available_memory_mb()` | Retrieve available physical memory in MB. |
| `get_power_status()` | Retrieve the active power scheme. |
| `get_uptime()` | Retrieve the last boot timestamp. |

### Environment & Registry

| Function | Description |
|---|---|
| `get_env(name)` | Retrieve an environment variable. |
| `set_env(name, value)` | Set a persistent environment variable. |
| `get_environment_variables()` | Retrieve environment variables. |
| `expand_env_string(str)` | Expand environment variables in a string. |
| `get_reg(key, value_name)` | Retrieve a registry value. |
| `set_reg(key, value_name, value, type)` | Create or modify a registry value. |
| `delete_reg(key, value_name)` | Delete a registry value. |
| `is_admin()` | Check administrative privileges. |

### File System

| Function | Description |
|---|---|
| `get_current_dir()` | Retrieve the current directory. |
| `set_current_dir(path)` | Change the current directory. |
| `list_dir(path)` | List directory contents. |
| `list_dir_full(path)` | List directory contents using full paths. |
| `make_dir(path)` | Create a directory. |
| `remove_dir(path, recursive)` | Remove a directory. |
| `copy_file(src, dest, overwrite)` | Copy a file. |
| `move_file(src, dest)` | Move a file. |
| `delete_file(path)` | Delete a file. |
| `file_exists(path)` | Check whether a file or directory exists. |
| `get_file_size(path)` | Retrieve file size in bytes. |
| `get_file_time(path)` | Retrieve file modification time. |
| `read_text_file(path)` | Read a text file. |
| `write_text_file(path, content)` | Write a text file. |
| `append_text_file(path, content)` | Append content to a text file. |
| `get_file_version(path)` | Retrieve file version information. |
| `get_file_properties(path)` | Retrieve file properties. |
| `get_special_folder(folder)` | Retrieve a special Windows folder path. |
| `create_shortcut(target, shortcut_path, arguments, description, icon_path, icon_index, working_dir)` | Create a Windows shortcut. |

### Process Management

| Function | Description |
|---|---|
| `run_command(cmd, wait)` | Execute a system command. |
| `run_program(program, args, wait)` | Launch an external program. |
| `run_elevated(cmd)` | Execute a command with elevated privileges. |
| `run_as_admin(cmd)` | Execute a command with administrative privileges and wait. |
| `get_process_list()` | Retrieve running processes. |
| `get_process_info(pid)` | Retrieve information about a process. |
| `kill_process(pid_or_name)` | Terminate a process. |

### Windows Services

| Function | Description |
|---|---|
| `start_service(name)` | Start a Windows service. |
| `stop_service(name)` | Stop a Windows service. |
| `restart_service(name)` | Restart a Windows service. |
| `get_service_status(name)` | Retrieve service status. |
| `list_services()` | List Windows services. |

### Networking

| Function | Description |
|---|---|
| `get_ip_config()` | Retrieve IP configuration. |
| `get_network_adapters()` | Retrieve network adapter information. |
| `get_dns_servers()` | Retrieve DNS server information. |
| `ping(host, count)` | Execute a ping operation. |
| `flush_dns()` | Flush the DNS resolver cache. |

### Power Management

| Function | Description |
|---|---|
| `shutdown(force, seconds)` | Shut down Windows. |
| `reboot(force, seconds)` | Restart Windows. |
| `hibernate()` | Hibernate the system. |
| `sleep_mode()` | Enter sleep mode. |
| `logoff()` | Log off the current user. |
| `lock_workstation()` | Lock the workstation. |

### Display & Desktop

| Function | Description |
|---|---|
| `get_screen_resolution()` | Retrieve screen resolution. |
| `set_screen_resolution(width, height)` | Change screen resolution. |
| `get_clipboard()` | Retrieve clipboard content. |
| `set_clipboard(text)` | Set clipboard content. |
| `open_with_default_app(path)` | Open a file with its default application. |
| `open_folder(path)` | Open a folder in Explorer. |
| `open_cmd(path)` | Open Command Prompt. |
| `open_powershell(path)` | Open PowerShell. |

### Windows Security

| Function | Description |
|---|---|
| `get_windows_defender_status()` | Retrieve Windows Defender status. |
| `scan_windows_defender(path)` | Initiate a Defender scan. |
| `get_firewall_status()` | Retrieve firewall status. |
| `enable_firewall(profile)` | Enable a firewall profile. |
| `disable_firewall(profile)` | Disable a firewall profile. |
| `add_firewall_rule(name, direction, action, protocol, local_port, remote_port, program)` | Add a firewall rule. |
| `delete_firewall_rule(name)` | Delete a firewall rule. |

### System Configuration

| Function | Description |
|---|---|
| `get_windows_features()` | Retrieve Windows optional features. |
| `enable_windows_feature(name)` | Enable a Windows feature. |
| `disable_windows_feature(name)` | Disable a Windows feature. |
| `get_hotfixes()` | Retrieve installed hotfixes. |
| `get_time_zone()` | Retrieve the current timezone. |
| `set_time_zone(tz)` | Change the timezone. |
| `list_time_zones()` | List available timezones. |
| `get_locale()` | Retrieve the system locale. |
| `set_locale(locale)` | Change the system locale. |
| `get_keyboard_layouts()` | Retrieve keyboard layouts. |
| `add_keyboard_layout(layout)` | Add a keyboard layout. |
| `remove_keyboard_layout(layout)` | Remove a keyboard layout. |
| `get_drives()` | Retrieve logical drive information. |
| `get_drive_space(letter)` | Retrieve information about a specific drive. |
| `get_installed_programs()` | Retrieve installed program information. |
| `uninstall_program(name)` | Request program uninstallation. |
| `get_startup_programs()` | Retrieve startup program information. |
| `add_startup_program(name, command)` | Add a startup program. |
| `remove_startup_program(name)` | Remove a startup program. |

### Scheduled Tasks

| Function | Description |
|---|---|
| `get_scheduled_tasks()` | Retrieve scheduled tasks. |
| `create_scheduled_task(name, program, arguments, schedule_type, start_time, days)` | Create a scheduled task. |
| `delete_scheduled_task(name)` | Delete a scheduled task. |
| `run_scheduled_task(name)` | Execute a scheduled task. |
| `end_scheduled_task(name)` | End a running scheduled task. |

### Event Logs & WMI

| Function | Description |
|---|---|
| `get_event_logs(log_name, count)` | Retrieve event logs. |
| `get_system_logs(count)` | Retrieve system logs. |
| `get_application_logs(count)` | Retrieve application logs. |
| `get_security_logs(count)` | Retrieve security logs. |
| `write_event_log(log_name, source, event_id, level, message)` | Write an event log entry. |
| `create_event_source(source, log_name)` | Create an event source. |
| `clear_event_log(log_name)` | Clear an event log. |
| `get_wmi(class, properties)` | Retrieve WMI class information. |
| `wmi_query(query)` | Execute a custom WMI query. |

### Version Information

| Function | Description |
|---|---|
| `version()` | Retrieve the library version. |

---

## Examples

### Retrieve System Information

```come
own "os.system.come"

system_info = os_info()

println "Windows Information"
println "-------------------"
println "Name: " + system_info.name
println "Version: " + system_info.version
println "Architecture: " + system_info.arch
println "Build: " + system_info.build
println "Computer: " + system_info.computer_name
println "Username: " + system_info.user_name
```

### List Running Processes

```come
own "os.system.come"

processes = get_process_list()

for process in processes {
    println process.name + " | PID: " + process.pid
}
```

### Retrieve Drive Information

```come
own "os.system.come"

drives = get_drives()

for drive in drives {
    println "Drive: " + drive.letter
    println "File System: " + drive.filesystem
    println "Total Size: " + to_string(drive.size)
    println "Free Space: " + to_string(drive.free)
}
```

### Read a Text File

```come
own "os.system.come"

content = read_text_file("example.txt")

println content
```

### Retrieve Network Configuration

```come
own "os.system.come"

network = get_ip_config()

println network
```

---

## Administrative Privileges

Certain functions require administrator permissions to operate successfully.

Examples include:

- Modifying protected registry entries.
- Managing Windows services.
- Changing system-wide configurations.
- Managing firewall rules.
- Enabling or disabling Windows features.
- Installing Windows updates.
- Modifying system locale and timezone settings.

Applications should verify their permission level before performing operations that require elevated privileges.

The library provides the `is_admin()` function for this purpose.

---

## Security Considerations

`os.system.come` interacts directly with operating system utilities and can perform operations that affect the overall Windows environment.

Developers should observe the following precautions:

1. Only execute system commands from trusted sources.
2. Validate user-provided arguments before passing them to system functions.
3. Avoid passing untrusted input directly into command execution functions.
4. Use administrative privileges only when necessary.
5. Exercise caution when modifying registry entries, firewall configurations, services, and system settings.
6. Confirm potentially disruptive operations before execution.
7. Avoid deleting or modifying files outside the application's intended scope.

**Important:** Several functions construct Command Prompt or PowerShell commands using supplied arguments. Unvalidated input may therefore introduce command-injection risks.

Some operations also return a simple `"ok"` value after issuing a command without independently verifying that the underlying Windows operation succeeded. Developers should not interpret this return value as guaranteed execution success.

---

## Platform Compatibility

`os.system.come` is currently designed specifically for Microsoft Windows.

Its functionality relies on Windows-specific system utilities, APIs, and configuration interfaces.

| Platform | Support |
|---|---|
| Windows | Supported |
| Linux | Not supported |
| macOS | Not supported |

The availability of individual functions may depend on Windows versions, installed system components, user permissions, and the continued availability of the underlying utilities.

---

## Limitations

The current implementation has several limitations:

- Windows is the only supported operating system.
- Some functions depend on legacy utilities such as WMIC.
- Certain operations require administrator privileges.
- Command execution results are not consistently validated.
- Some system information may be unavailable depending on the Windows environment.
- The library primarily uses Windows command-line utilities and PowerShell rather than implementing every operation through direct native API bindings.

These limitations may be addressed in future releases.

---

## Official Status

`os.system.come` is an official library developed as part of the **COME programming language ecosystem**.

It is intended to extend the capabilities of COME applications by providing access to Windows operating system functionality through a unified library.

The project follows the development direction and ecosystem of COME.

---

**Project:** os.system.come  
**Language:** COME  
**Platform:** Microsoft Windows  
**Version:** 1.0.0  
**Status:** Official COME Library

