# Standardized Workspace Types
## EC2-Windows

![workspace-windows](res/img/workspace-ec2-windows.PNG)

This is the standardized windows virtual workspaces with various memory and computation configurations we offer to fulfill different analytic needs. The features of this workspace is as follows: 
- Version 6.3
- An EC2 Windows instance with RDP access
- Secure compute in the cloud
- System Manager (SSM) Agent installed
- Enhanced Security Configurations at launch
- Windows Server 2022
- Instances automatically shut down after an hour of idle CPU
- Includes metadata v2 enforcement
- Preinstalled: Qualys Cloud Agent, python, awscli, R/RStudio, Snowflake ODBC, Java, Chrome, Firefox, git, and git desktop

### Detailed list of Baseline Programs at Launch
```
Amazon CloudWatch Agent
Amazon EC2Launch
Amazon SSM Agent
AWS Command Line Interface v2
AWS PV Drivers
AWS Tools for Windows
aws-cfn-bootstrap
Java 8 Update 321 (64-bit)
Java Auto Updater
Microsoft Edge
Microsoft Visual C++ 2019 X64 Additional Runtime - 14.29.30135
Microsoft Visual C++ 2019 X64 Minimum Runtime - 14.29.30135
Python 3.10.1 Add to Path (64-bit)
Python 3.10.1 Core Interpreter (64-bit)
Python 3.10.1 Development Libraries (64-bit)
Python 3.10.1 Documentation (64-bit)
Python 3.10.1 Executables (64-bit)
Python 3.10.1 pip Bootstrap (64-bit)
Python 3.10.1 Standard Library (64-bit)
Python 3.10.1 Tcl/Tk Support (64-bit)
Python 3.10.1 Test Suite (64-bit)
Python 3.10.1 Utility Scripts (64-bit)
Python Launcher
Qualys Cloud Security Agent
SnowflakeODBCDriver64Bit
WinFsp 2021
```

## EC2-Linux

![workspace-linux](res/img/workspace-ec2-linux.PNG)

This is the standardized linux virtual workspaces with various memory and computation configurations we offer to fulfill different analytic needs. The features of this workspace is as follows: 
- Version 6.1
- An EC2 Linux instance with SSH access
- Secure compute in the cloud
- System Manager (SSM) Agent installed 
- ec2-user admin rights disabled
- Automatic patching at launch
- Qualys Cloud Agent installed
- X11 Forwarding ready
- Preinstalled: OpenJDK
- Instances automatically shut down after an hour of idle CPU


## AWS-Sagemaker-Notebook

![workspace-sagemaker](res/img/workspace-sagemaker-jupyter.PNG)

This is the web-based Jupyter Notebook workspace utilizing AWS Sagemaker service (AWS managed service so we don't have control over the underlying computing nodes). The features of this workspace is as follows: 
- Version 2.1
- TensorFlow
- Apache MXNet
- Scikit-learn
- System Manager (SSM) Agent installed 
- Instances automatically shut down after an hour of idle CPU


# Specialized Workspace Types

**Please proceed with caution with all specialized workspace types, as it may incur much higher costs. We highly recommend you to consult with someone from our engineer team to identify the most appropriate workspace type for your analysis**

## EC2-Special-SAS

![workspace-windows-sas](res/img/workspace-ec2-windows-sas.PNG)

This is a specialized windows virtual workspaces with SAS pre-installed (central lincense). Due to existing SAS-dependent workloads with high demands on memory and storage, we have offered more memory-intensitve EC2 instances beyond the standardized workspace types, which may also incur higher costs. The features of this workspace is as follows: 
- Version 6.2
- All features from the standardized windows workspace
- SAS 9.4 M7
- Additional memory-intensive configurations
- Additional storage
    - 60GB Core disk (SSD)
    - 250GB SAS_TEMP disk (SSD)
    - 500GB SAS_EXPORT disk (Throughput-Optimized HDD)
- Cost-effective storage
    - Network-mounted study buckets

### Detailed list of Baseline Programs at Launch
```
Amazon CloudWatch Agent
Amazon SSM Agent
AWS Command Line Interface v2
AWS PV Drivers
AWS Tools for Windows
aws-cfn-bootstrap
Java 8 Update 321 (64-bit)
Java Auto Updater
Microsoft Access database engine 2010 (English)
Microsoft Visual C++ 2010 x64 Redistributable - 10.0.40219
Microsoft Visual C++ 2010 x86 Redistributable - 10.0.40219
Microsoft Visual C++ 2013 x64 Additional Runtime - 12.0.21005
Microsoft Visual C++ 2013 x64 Minimum Runtime - 12.0.21005
Microsoft Visual C++ 2013 x86 Additional Runtime - 12.0.21005
Microsoft Visual C++ 2013 x86 Minimum Runtime - 12.0.21005
Microsoft Visual C++ 2019 X64 Additional Runtime - 14.28.29913
Microsoft Visual C++ 2019 X64 Minimum Runtime - 14.28.29913
Microsoft Visual C++ 2019 X86 Additional Runtime - 14.26.28720
Microsoft Visual C++ 2019 X86 Minimum Runtime - 14.26.28720
Microsoft Visual Studio 2010 Tools for Office Runtime (x64)
PMN DataMart Client
psqlODBC_x64
Python 3.10.1 Add to Path (64-bit)
Python 3.10.1 Core Interpreter (64-bit)
Python 3.10.1 Development Libraries (64-bit)
Python 3.10.1 Documentation (64-bit)
Python 3.10.1 Executables (64-bit)
Python 3.10.1 pip Bootstrap (64-bit)
Python 3.10.1 Standard Library (64-bit)
Python 3.10.1 Tcl/Tk Support (64-bit)
Python 3.10.1 Test Suite (64-bit)
Python 3.10.1 Utility Scripts (64-bit)
Python Launcher
Qualys Cloud Security Agent
SAS Enterprise Guide 8.3 (32-bit)
SAS Studio 3.71 Single-User Edition
SAS Studio 3.81 Single-User Edition
SnowflakeODBCDriver64Bit
```

## EC2-Special-CLAMP

![workspace-windows-clamp](res/img/workspace-ec2-windows-clamp.PNG)

This is a specialized windows virtual workspaces with CLAMP pre-installed (central lincense). CLAMP is a licensed natural language processing tool that can be both run by GUI or CLI. Due to existing CLAMP-dependent workloads with high demands on memory and storage, we have offered more memory-intensitve EC2 instances beyond the standardized workspace types, which may also incur higher costs. The features of this workspace is as follows: 
- Version 6.2
- All features from the standardized windows workspace
- CLAMP CLI/GUI
- PyCharm CE
- Additional memory-intensive configurations
- Additional storage

### Detailed list of Baseline Programs at Launch
```
Amazon CloudWatch Agent
Amazon SSM Agent
AWS Command Line Interface v2
AWS PV Drivers
AWS Tools for Windows
aws-cfn-bootstrap
Java 8 Update 333 (64-bit)
Java Auto Updater
Microsoft Visual C++ 2019 X64 Additional Runtime - 14.28.29913
Microsoft Visual C++ 2019 X64 Minimum Runtime - 14.28.29913
Python 3.10.5 Add to Path (64-bit)
Python 3.10.5 Core Interpreter (64-bit)
Python 3.10.5 Development Libraries (64-bit)
Python 3.10.5 Documentation (64-bit)
Python 3.10.5 Executables (64-bit)
Python 3.10.5 pip Bootstrap (64-bit)
Python 3.10.5 Standard Library (64-bit)
Python 3.10.5 Tcl/Tk Support (64-bit)
Python 3.10.5 Test Suite (64-bit)
Python 3.10.5 Utility Scripts (64-bit)
Python Launcher
Qualys Cloud Security Agent
SnowflakeODBCDriver64Bit
```
