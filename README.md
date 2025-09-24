# Campus Course & Records Manager (CCRM)

Overview CCRM is a console-based Java SE application to manage students, courses, enrollments, grades, transcripts, and file operations (import/export/backup). It demonstrates core Java concepts including OOP pillars, interfaces/abstract classes, enums, lambdas, Streams, Date/Time API, NIO.2, recursion, exceptions, and design patterns (Singleton & Builder).

# How to Run

Prerequisites: JDK 17+ on Windows.
# Compile & Run:
.\compile.bat

# Packages:
edu.ccrm.cli – Menu-driven CLI
edu.ccrm.domain – Core domain entities and enums
edu.ccrm.service – Services for students/courses/enrollment/transcripts
edu.ccrm.io – Import/Export and Backup (NIO.2)
edu.ccrm.util – Validators, comparators, recursion utilities
edu.ccrm.config – AppConfig (Singleton), DataStore (in-memory)
edu.ccrm.exceptions – Custom exceptions
Minimum Demo Flow

# AppConfig loads config (data folder) on start.
CLI menu to manage Students, Courses, Enrollment, Grades.
Enroll students, record grades, print transcript (polymorphism & toString()).
Export data then run Backup to timestamped folder.
Program prints a short platform note (Java SE vs ME vs EE) at exit.
Java Platform Notes

# Evolution (brief):

1995: JDK Beta released as "Oak" by Sun Microsystems.
1996: JDK 1.0 - First public version, focused on applets and basic GUI.
1997: JDK 1.1 - Introduced inner classes, JDBC, and RMI.
2000: J2SE 1.3 - Improved performance and added HotSpot JVM.
2002: J2SE 1.4 - Added assertions, regular expressions, and NIO.
2004: J2SE 5.0 - Brought generics, enums, annotations, and autoboxing.
2006: Java SE 6 - Enhanced scripting support and compiler API.
2011: Java SE 7 - Introduced try-with-resources, NIO.2, and diamond operator.
2014: Java SE 8 - Added lambdas, Streams API, and modern Date/Time API.
2017: Java SE 9 - Implemented modules (Project Jigsaw).
2018: Java SE 11 (LTS) - Removed Java EE modules, added HTTP Client.
2021: Java SE 17 (LTS) - Sealed classes, pattern matching for switch.
2023: Java SE 21 (LTS) - Virtual threads, structured concurrency.
2025: Java SE 24 - Latest as of March 2025, with enhancements in pattern matching and foreign function/memory API.
Java ME vs SE vs EE (summary):

ME: Mobile/embedded profile, constrained devices.
SE: Core Java platform for desktop/server apps (this project).
EE: Enterprise stack (Servlets, JPA, CDI) built on top of SE for large-scale apps.
JDK, JRE, JVM

JVM: Runtime engine executing bytecode.
JRE: JVM + core libraries to run apps.
JDK: JRE + development tools (javac, javadoc) to build apps.
Windows Install & Eclipse Setup

Install JDK 17+, set JAVA_HOME, verify with java -version and javac -version.
In Eclipse: File → New → Java Project → Add src folder → Create edu.ccrm.Main → Run.
Add your screenshots to screenshots/.
Assertions

Enable with java -ea -cp out edu.ccrm.Main.
Assertions used for invariants (non-null IDs, credit bounds).
