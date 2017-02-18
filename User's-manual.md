|                                                          |                             |
|----------------------------------------------------------|-----------------------------|
| <img src="um-media/image1.tiff" width="242" height="426" /> | Pseudocode                  
                               
  Programming                  
                               
  Assistant                    
                               
  *for* **C**                  
                               
  User's Manual   
                               
  Initial version: 04/22/15                     |



Overview
========

Welcome to the Pseudocode Programming Assistant for C, or PPA4C for short. PPA4C is a program for learning and practicing writing programs in C by using pseudocode, which are easy-to-understand descriptions of how programs work. A student learning to program in C will enjoy using this program to study or review many important concepts using short, multiple-choice format exercises.

Background
----------

Pseudocode is an informal programming language used to describe a program or algorithm, usually written in a natural language (e.g. English) that a human programmer understands (rather than a computer; Deitel & Deitel, 2010). Individual lines of pseudocode can represent the same actions as lines of code in an actual programming language, but it is much easier for the programmer to understand pseudocode. Pseudocode is typically used as a tool by programmers when designing an algorithm or implementation prior to writing it in an actual programming language, as well as used in courses involving programming . Although there are other ways of conveying algorithms in a human-readable format, such as with flowcharts, pseudocode is written in a way that lends itself to direct translation into a written programming language. Pseudocode use is widespread, so a programmer should be comfortable with understanding others' pseudocode, as well as be able to write good pseudocode when documenting their own programs. There are many programs and websites for programming practice and even complete introductory programming courses, including Codeacademy.com (2015), code.org (2015), and KhanAcademy.org (2015). There does not yet appear to be a prior solution for the purpose of providing pseudocode practice.

System description
------------------

PPA4C

Purpose of this document
------------------------

This User's Manual will explain to the user the general installation and usage of the product.

"What is the product?"
----------------------

"What does it provide?"
-----------------------

"What is the scope of the product?"
-----------------------------------

The product is designed to facilitate mainly the review of C programming topics through brief articles, and administer companion exercises for each topic in the form of . The program is not a comprehensive course on C programming, since it does not discuss the topics in great detail, nor does it require the user to write a complete program "from scratch" and without notes. The topics discussed do not focus on general but important programming concepts such as problem solving or algorithm design, and it does not discuss many of the more advanced programming topics that a student might eventually need to learn.

"Who would use it?"
-------------------

The product is intended for use by those learning or reviewing C programming, e.g. a first semester programming student.

"Any assumptions?"
------------------

Requirements
============

The minimum system requirements to run PPA4C are derived from the requirements for Oracle's Java platform. Java is available for most modern operating systems, including Windows, OS X, and Linux. Java can be obtained as a free download from http://www.java.com. Note that Administrator privileges are required for installing Java; administrator privileges are not required (and should not be used) to run PPA4C. There are no other requirements aside from those given for Java. Internet access is only required to visit links provided in PPA4C; the rest of the program can be used without Internet access. PPA4C was developed and tested on Windows 7, Windows 8.1, OS X 10.10 "Yosemite", and Linux with Java versions 7 and 8; other platforms and configurations with as early as Java version 6 update 10 should work, but have not been tested. Java 8 is the version currently supported by Oracle for end users.

It is assumed that Java is installed on the user's computer; the installation of Java is not covered in this document. For reference, the current Java 8 requirements for Windows and OS X as stated on Java's website (Oracle, 2015) are listed here:

|                                                                                                                                                                                          |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| #### Java 8 System Requirements                                                                                                                                                          
                                                                                                                                                                                           
 Detailed information on system requirements for Java 8 are available at [Java 8 Supported System Configurations.](http://www.oracle.com/technetwork/java/javase/certconfig-2095354.html)  
                                                                                                                                                                                           
 #### Windows                                                                                                                                                                              
                                                                                                                                                                                           
 -   Windows 8 (Desktop)                                                                                                                                                                   
                                                                                                                                                                                           
 -   Windows 7                                                                                                                                                                             
                                                                                                                                                                                           
 -   Windows Vista SP2                                                                                                                                                                     
                                                                                                                                                                                           
 -   Windows Server 2008 R2 SP1 (64-bit)                                                                                                                                                   
                                                                                                                                                                                           
 -   Windows Server 2012 (64-bit)                                                                                                                                                          
                                                                                                                                                                                           
 -   RAM: 128 MB                                                                                                                                                                           
                                                                                                                                                                                           
 -   Disk space: 124 MB for JRE; 2 MB for Java Update                                                                                                                                      
                                                                                                                                                                                           
 -   Processor: Minimum Pentium 2 266 MHz processor                                                                                                                                        
                                                                                                                                                                                           
 -   Browsers: Internet Explorer 9 and above, Firefox, Chrome                                                                                                                              
                                                                                                                                                                                           
 #### Mac OS X                                                                                                                                                                             
                                                                                                                                                                                           
 -   Intel-based Mac running Mac OS X 10.8.3+, 10.9+                                                                                                                                       
                                                                                                                                                                                           
 -   Administrator privileges for installation                                                                                                                                             
                                                                                                                                                                                           
 -   64-bit browser                                                                                                                                                                        
                                                                                                                                                                                           
 A 64-bit browser (Safari, Firefox, or Chrome for example) is required to run Oracle Java on Mac OS X.                                                                                     |

"What must the user already know?"
----------------------------------

The end user must have basic computer literacy to use PPA4C, including being able to open programs; browse the Internet (when using included online resources); and if necessary, be able to install programs (a computer administrator or other qualified individual may be able to assist with installation). The user must also be studying or already familiar with basic C programming, since the product is not a complete course on C programming. The typical first-semester programming student is likely to have sufficient computer knowledge to be able to install, navigate, and fully use PPA4C.

"What it does"
--------------

Using PPA4C
===========

Exactly how to install and use
------------------------------

What does the user do to get and start the system
-------------------------------------------------

PPA4C does not require permanent installation on the user's computer: no install wizard or configuration needs to be completed before using PPA4C. The program can be run directly from the PPA4C.jar file on physical media (CD-ROM or USB). (Downloading from the Internet may be possible at a later date.) Opening PPA4C.jar should cause the program to appear momentarily.

Note: on recent versions of OS X, a message stating that **“PPA4C.jar” can’t be opened because it is from an unidentified developer** might appear:

<img src="um-media/image2.png" width="531" height="327" />

To proceed with launching, right-click or control-click on PPA4C.jar and click Open. Click OK on the dialog that appears, and the program should launch.

Navigating PPA4C is done entirely with the mouse.

"What does the user get out of the system? What are the benefits"
-----------------------------------------------------------------

After using PPA4C, the user will become more familiar with concepts in C programming as well as with reading pseudocode and translating it into a real program. Further, by exposing the user to examples of pseudocode, the user will be more inclined and better equipped to write pseudocode for their own programs in the future.

Sample sessions
===============

A session is started by opening PPA4C.jar, in this case by double-clicking PPA4C.jar in the file explorer where it had been downloaded. The program appears, displaying the title window.

<img src="um-media/image3.png" width="353" height="247" />

PPA4C.jar being opened from file explorer

The user is then to navigate to the topics list on the left-hand side of the screen. Selectable topics appear as documents, whereas other topics reside in categories, which appear as directories (folders). The user chooses a topic by clicking the name of the topic in the tree. The right-hand side of the screen updates to show the topic.

<img src="um-media/image4.png" width="480" height="270" />

*Title screen when PPA4C opens*

*Once the *

<img src="um-media/image5.png" width="480" height="270" />

*Example of correctly answering an exercise*

<img src="um-media/image6.png" width="480" height="270" />

*Example of incorrectly answering the exercises*

Troubleshooting
===============

| Problem                                                                                                                                           | Possible causes                                                               | Recommended solution                                                                                                            |
|---------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| After double-clicking PPA4C.jar on OS X, the following message appears: “PPA4C.jar” can’t be opened because it is from an unidentified developer. | The PPA4C.jar is not yet signed by the developers to pass Gatekeeper on OS X. | Right-clicking or control-clicking should and then clicking Open should allow running the unsigned program. See "Installation". |
| After double-clicking PPA4C.jar on Windows, a dialog appears asking "Choose the program you want to use to open this file"                        | Java is not installed                                                         | Install an up-to-date version of Java from java.com; go to "Do I have Java?" to verify that it is installed properly.           |
|                                                                                                                                                   | Java is installed, but Windows is not configured to open .jar files           | Reinstall Java.                                                                                                                 |
| The text and user interface elements are too small.                                                                                               | The user's computer has a high-DPI display, and PPA4C is not high-DPI aware.  | As a workaround, set the screen resolution to a lower setting while using PPA4C.                                                |
|                                                                                                                                                   |                                                                               |                                                                                                                                 |

References
==========

C Programming resources
-----------------------

Many resources are available online for studying different C programming topics. PPA4C has linked to several of these resources from the descriptions in the topics that can then be viewed from a web browser. These have been reproduced here for convenience:

-   Topic

    -   Resource title. Link

-   Pointers

    -   tutorialspoint. http://www.tutorialspoint.com/cprogramming/c\_pointers.htm

-   Conditionals

    -   tutorialspoint. http://www.tutorialspoint.com/cprogramming/c\_decision\_making.htm

Java resources
--------------

Complete details for downloading, installing, and maintaining Java, as well as resources to learn more about Java in general, are available on the Java website: http://www.java.com/
