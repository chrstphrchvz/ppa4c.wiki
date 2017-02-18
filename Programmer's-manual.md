### Pseudocode<br>Programming<br>Assistant<br>_for_ **C**

### Programmer's Manual  
**Initial version: 04/29/15**

# Overview

Welcome to the Pseudocode Programming Assistant for C, or PPA4C for short. PPA4C is a program for learning and practicing writing programs in C by using pseudocode, which are easy-to-understand descriptions of how programs work. A student learning to program in C will enjoy using this program to study or review many important concepts using short, multiple-choice format exercises.

### Background

Pseudocode is an informal programming language used to describe a program or algorithm, usually written in a natural language (e.g. English) that a human programmer understands (rather than a computer; Deitel & Deitel, 2010). Individual lines of pseudocode can represent the same actions as lines of code in an actual programming language, but it is much easier for the programmer to understand pseudocode. Pseudocode is typically used as a tool by programmers when designing an algorithm or implementation prior to writing it in an actual programming language, as well as used in courses involving programming . Although there are other ways of conveying algorithms in a human-readable format, such as with flowcharts, pseudocode is written in a way that lends itself to direct translation into a written programming language. Pseudocode use is widespread, so a programmer should be comfortable with understanding others' pseudocode, as well as be able to write good pseudocode when documenting their own programs. There are many programs and websites for programming practice and even complete introductory programming courses, including Codeacademy.com (2015), code.org (2015), and KhanAcademy.org (2015). There does not yet appear to be a prior solution for the purpose of providing pseudocode practice.

### Purpose of this document

This Programmer's Manual will explain to the programmer the general purpose of the product, the general flow of both the user interface and the internal system, the implemented classes and their organization, and how to edit and modify the program.

### Product description

PPA4C is a product whose main function is to help new programmers understand the relationship between pseudocode and the C programming language. PPA4C includes descriptions of basic coding concepts that low level programmers can understand such as loops, if-else statements, and conditional constructs. PPA4C also gives the user a chance to practice the concepts they have learned. This is done through exercises offered to the user after reading a description of the topic.

### Product scope

The product is designed to facilitate mainly the review of C programming topics through brief articles, and administer companion exercises for each topic in the form of . The program is not a comprehensive course on C programming, since it does not discuss the topics in great detail, nor does it require the user to write a complete program "from scratch" and without notes. The topics discussed do not focus on broader yet important programming concepts such as problem solving or algorithm design, and it does not discuss many of the more advanced programming topics that a student might eventually need to learn. The chosen set of topics was deemed sufficient for the prototype nature of PPA4C.

### User criteria

The product is intended for use by those learning or reviewing C programming, e.g. a first semester programming student. Further, the user of PPA4C is assumed be studying or is already familiar with basic C programming, since the product is not a complete course on C programming. The typical first-semester programming student is likely to have sufficient computer knowledge to be able to install, navigate, and fully use PPA4C.

### Developer criteria

The ideal developer working on PPA4C has working knowledge of programming in Java and the Swing toolkit. However, basic familiarity with Java, combined with resources on Swing, should be sufficient for many programmers to develop PPA4C; in fact, writing PPA4C was how some of the authors learned Swing programming and its features.

# Installation

### Development environment

Almost all Java programming was done in JDT for Eclipse (versions Mars and Luna), and most Swing programming was done using the WindowBuilder plugin. Although the codebase is IDE-neutral, it may not be possible to work on the project directly from other IDEs, e.g. Netbeans, without following a specific import procedure (not described in this document).

WindowBuilder is not required for editing the Swing code, but as a WYSIWYG tool, it is a very convenient alternative to writing hundreds of Swing statements by hand. Editing a JFrame or JPanel class is possible by setting the editor to WindowBuilder instead of the default Java editor, and the WYSIWYG workspace can be accessed from the Design tab.

Composing the content for PPA4C was done using plain-text editors (e.g. Notepad), and either an WYSIWIG HTML editor or a rich text editor (e.g. Microsoft Word) with HTML export. Additional tools were used to generate graphical content.

### Obtaining the PPA4C source code

The source code for PPA4C can be obtained online from the Github repository at, then choosing "Download ZIP" from "Clone or Download". The root folder should be copied to hard disk or other media prior to modification and compilation. Alternatively, developers familiar with the git tool can clone the repository.

### Compiling PPA4C from Eclipse

With the root folder available, PPA4C can be imported and compiled from Eclipse JDT. By creating a new Java project (File > New Java Project) and then specifying the root folder as the project location, Eclipse will automatically find and configure the src folder.

Running and debugging PPA4C is done by selecting the control/PPA4C.java class and choosing Run > Run or Run > Debug; this compiles PPA4C to a "bin" folder inside the project directory with the resources and bytecode, and then opens an instance of PPA4C.

### Generating runnable .jar and Windows executable .exe files

For generating new .jar and .exe files, the convention for the filenames is `ppa4c-yyyymmdd-r#` followed by the extension, where `yyyymmdd` is the date of the version (e.g. `20161020`) and `r#` is incremented for new versions (e.g. `r3`). This convention is borrowed from other projects such as DrJava.

To generate a .jar file in order to run PPA4C on any supported Java platform, Eclipse JDT offers a wizard under File > Export > Java > Runnable JAR file; using the default options will create a jar inside the project directory. To prevent errors during this process, use Project > Clean… to clean the PPA4C project build directories so that PPA4C is recompiled from scratch when generating the .jar. 

To generate a .exe file for use on Windows, the [Launch4j Executable Wrapper](http://launch4j.sourceforge.net/) is used to generate an .exe from the .jar file generated in Eclipse. This can be done without embedding the JRE for compactness; users will have to install JRE on their computers.

An XML configuration file `launch4j_config.xml` is included to generate the .exe automatically. Updates to PPA4C can specify new `jar` and `outfile` versions:  
```xml
<launch4jConfig>
  <headerType>gui</headerType>
  <outfile>ppa4c-20161020-r3.exe</outfile>
  <jar>ppa4c-20161020-r3.jar</jar>
  <jre>
    <minVersion>1.8.0</minVersion>
  </jre>
</launch4jConfig>
```

Then the appropriate command for running Launch4j is used.  
On Windows:  
```
C:> C:\Users\me\Downloads\launch4j\launch4j.exe C:\Users\me\Documents\GitHub\ppa4c\launch4j_config.xml
```
On Mac/Linux:  
```
$ ~/Downloads/launch4j/launch4j ~/git/ppa4c/launch4j_config.xml 
```

The output of Launch4j should be similar to the following:  
```
launch4j: Compiling resources
launch4j: Linking
launch4j: Wrapping
launch4j: Successfully created ppa4c-20161020-r3.exe
```

# Requirements

The minimum system requirements to run PPA4C are derived from the requirements for Oracle's Java platform. Java is available for most modern operating systems, including Windows, OS X, and Linux. Java can be obtained as a free download from [http://www.java.com](http://www.java.com). Note that Administrator privileges are required for installing Java; administrator privileges are not required (and should not be used) to run PPA4C. There are no other requirements aside from those given for Java. Internet access is only required to visit links provided in PPA4C; the rest of the program can be used without Internet access. PPA4C was developed and tested on Windows 7, Windows 8.1, OS X 10.10 "Yosemite", and Linux with Java versions 7 and 8; other platforms and configurations with as early as Java version 6 update 10 should work, but have not been tested. Java 8 is the version currently supported by Oracle for end users.

It is assumed that Java is installed on the user's computer; the installation of Java is not covered in this document. The system requirements for the latest Java can be found online at [http://java.com/en/download/help/sysreq.xml](http://java.com/en/download/help/sysreq.xml). 

### Functional list

<u>User</u>

- The user will be able to improve their ability understanding pseudocode and writing in the C programming language through practice problems.
- The user will be able to navigate through topics using a topic tree
- The user will be able to switch topics using the tree
- The user will be able to correct exercises if answers provided were incorrect
- The user will be able to adjust window sizes based on his or her preferences

<u>System</u>

- The system will be able to provide exercises through multiple choice drop-down box format.
- The system will be able to provide different exercises based on topic.
- The system will be able to verify user choices to determine validity of answer.
- The system will be able to provide a good description of each topic before each exercise
- The system will provide understandable pseudocode for translation

# Design

This section discusses the architecture and user interface of PPA4C. While the goals of PPA4C have remained the same throughout development, the design has changed somewhat from the initial proposal in the _Design_ document.

### Architecture

PPA4C is a monolithic application in the sense that there are no independent, communicating subsystems defined as part of it; however, there are some nested dependencies between classes to be able to generalize some of the functionality. The flow diagram below is a representation of the functional dependency between classes during program operation with respect to the actions from the user. (Note that many actions are handled by the toolkit rather than by the system, e.g. tabbed pane navigation.)

![Architecture flow diagram](pm-media/architecture.png)

The control class acts as the entry point for the program and is responsible for creating and displaying the main window. All other "control code" within the main window and its child panels is delegated to the main window class and children classes, and so on.

The following describes the abstract data structures in PPA4C, bottom-up:

- An object class Choice was created to represent the individual distractors of areas needed to be completed by the user. The attributes of a Choice are a String, representing the distractor, and a Boolean to represent its truth value.
- Arrays of Choice objects are used to form a single set of distractors that the user selects from for each incomplete area of the C form. Like most multiple-choice format assessments, only one Choice may have a truth value of true; the rest must be defined as false.
- A data structure was created to define the C form for each exercise. This data structure was encoded as a two dimensional Object array: lines of the rendered C form are based on rows of the array, and elements in each row are either strings, which represent static text of the form, or Choice objects, which represent incomplete, interactive areas.

The FGCP (FormGeneratedContentPanel) class was created to convert the array for an exercise into UI components to be placed in the program at runtime. This serves as an alternative to hard-coding every UI component for every exercise individually. The FGCP is also responsible for grading the exercise upon request by the user, as it examines the truth values for the user's selections.

PPA4C accesses its descriptions and practice problems for each exercise from  various html and txt files found under /src/resources.

### User interface and experience

The user interface was designed to incorporate familiar components and provides a completely mouse-driven experience. All aspects of the product are accessible from within a few clicks, and a minimal number of screens and dialogs help keep the user focused.

The user experience is outlined in the flow diagram below; this shows the high-level actions the user can take in the program and in what order they occur.

![UX flow diagram](pm-media/ux.png)

When opened, the PPA4C main window is divided into the topics browser on the left, and the title panel on the right. The title panel shows the full name of the program and an appealing illustration.

Main window at title screen

![title screen](pm-media/title.png)

Main window with exercise

![exercise](pm-media/exercise.png)

Topics browser

![topics](pm-media/topics.png)

The purpose of the topic list is to provide the user an at-a-glance view of available topics and exercises, and allow them to choose an exercise quickly and efficiently.

The topic list is a tree of the individual topics (as directories) and their exercises (as nodes within those directories); the list can be scrolled if the window size is limited.


Exercise panel

- Description

The description shows a text area for displaying the background and reference information from a single HTML file. C code and example output should be formatted as fixed width (using an appropriate font, e.g. Consolas), and to help distinguish this from other portions of the description screen allows the description text area to be scrolled if it does not fit in the size of the window.

![description](pm-media/description.png)

- Practice

The pseudocode is the prewritten example "algorithm" that then needs to be translated into C code by the user. This pseudo code is should be easy for a human to understand by just reading aloud. The pseudocode examples are all plain text (variable width), but use whitespace (indentation and newlines)as hints to the programmer on what should constitute a statement or line of the C program.

The practice form is where the user is entering their work. The form resembles a typed C source file, although incomplete; one or more areas are replaced by combo boxes for the user to select from two or more distractors that complete the source file. These distractors may be selected by similarity, e.g. `int` vs `int[]` in an array exercise, or `printf()` vs `scanf()` for an I/O exercise.

![practice](pm-media/practice.png)

Feedback

The feedback dialog appears after clicking the"Check Work" button on the practice screen. If the exercise has been completed successfully, the dialog congratulates the user, the exercise window is closed and the topic list appears.

If the user did not successfully complete the exercise before clicking "Check Work,"the dialog instead says to try again, and offers additional advice on the specific exercise.

The feedback dialog is dismissed either by the OK button or by clicking on the 'X' of the dialog's window.

- "bad"

![bad feedback](pm-media/bad.png)

- "good"

![good feedback](pm-media/good.png)


# Source code

This section describes the overall source code hierarchy, and discusses the implementation of the major components of the system by elaborating on the functionality and operation of the important system classes.

The overall design has the program separated into packages: `control`, `exercise`, `mainWindow`, `topicBrowser`, and `resources`. The major classes are the main control class (`control.PPA4C`), the main window JFrame class (`mainWindow.MainWindow`), the topics browser JPanel class (`topicBrowser.topicBrowserPanel`), the exercise JPanel class (`exercise.ExercisePanel`), the superclass for the exercises (`exercise.ExerciseTemplate`), and the title JPanel class (`title.TitlePanel`).

### PPA4C Control class

The main method of the `control.PPA4C` class is the entry point of the program. The only implemented functionality for this class is to set the Swing "look and feel" for the program to Nimbus, and create a new instance of `mainWindow.MainWindow`.

### Main window

The main window contains the UI of the entire program minus the feedback dialogs. The main window is divided using a JSplitPane into the topics browser on the left, and either the title screen (when PPA4C is launched) or the exercise panel on the right. The title bar of the main window normally reads "PPA4C" plus the name of the currently selected exercise, if any. The right component of `mainWindow`'s JSplitPane is dynamically set from within an event listener in the class for the topic browser; the constructor for the topic browser was written such that it requires passing a reference to `mainWindow`'s JSplitPane. The main window is also set to automatically maximize itself when PPA4C is launched.

### Topic browser panel

The topic browser panel uses a JTree to list the topics for the exercise, as well as combine some exercises into expandable categories. The event listener in the topic browser class responds to a single click on a topic, and creates a new exercise panel.

Maintaining a list of topics with a JTree was not as easy as anticipated; it was not possible to modify the JTree in WindowBuilder, so topics were added by hand.

A local `Topic` class was created to contain the human-readable `nodeString` for each exercise, and a `classString` that could be used to create an instance of exercise's class through reflection. By setting the `toString` method for the `Topic` class to return the `nodeString`, instances of `Topic` were used to list each leaf node of the JTree using the `DefaultMutableTreeNode` constructor. The event listener then determines if the selected node is an instance of `Topic`; if it is, it uses the `Topic`'s `classString` to create the exercise panel and places it inside the main window.

### Exercise panel

The exercise panel uses a JTabbedPane to separate the description area from the practice area. The practice area uses a JSplitPane to separate the pseudocode and the C form, and contains a JButton in the lower right-hand corner to allow the user to check their work. The description and pseudocode are rendered from files using JEditorPane and JTextArea respectively, nested inside JScrollPane.

The exercise panel contains an event listener that is responsible for listening for the user pressing the Check Work button. When this occurs, the C form is graded (through FGCP) and the appropriate feedback dialog is presented.

### Exercise format

The design of the exercise is such that it is hardcoded to the program, but in a way that allows for exercises to be added without difficulty. Each exercise in PPA4C is a subclass of `exercise.ExerciseTemplate`, declared using `extends:`

```java
package exercise;

public ExerciseName extends ExerciseTemplate {...}
```

Each exercise has the following items:

- `Object[][] lineArray`: a two-dimensional array for the content of the C code form. Each row is itself a one-dimensional `Object[]` array corresponding to each printed line of the form, which contain (at least \_) elements either of type `String` or `Choice[]`:
  - `String` elements correspond to static text in the C code form. Since these are to be rendered using JLabel components, which allows for formatting using HTML, the content of these strings is enclosed by the `<html>` and `<code>` tags, giving the rendered form the appearance of source code in an editor, without having to use additional methods to format the JLabel itself.
  - `Choice[]` elements are used to represent the user-selectable items in the form in a multiple-choice format. Each `Choice` is created using the `Choice(String choiceString, boolean choiceIsCorrect)` constructor, where the text for each distractor is `choiceString` and its truth value is `choiceIsCorrect`. For proper program operation, **only one distractor per `Choice[]` can be true**; there is currently no mechanism that checks if this condition is neglected (i.e. the program's behavior is undefined for cases where multiple Choice elements are correct). Each `Choice[]` is rendered using `JComboBox<String>`, which also supports HTML formatting, so the `<html>` and `<code>` tags are used in each choiceString as well.
  - Note that in the HTML formatted strings, some characters must be escaped using the HTML escape entities, e.g. `&lt;` for `<`, and `&#09;` for `\t`, and not the usual string escape sequences, in order to be rendered by the Swing component.
- `String descriptionPath`: the relative path to the .html file for the exercise description, which will be rendered using JEditorPane.
- `String pseudocodePath`: the relative path to the .txt file for the exercise pseudocode, which will be rendered using JTextArea.
- `String goodFeedbackPath`, badFeedbackPath: the relative paths to the .html files for the exercise feedback when the user's work is correct (good) and incorrect (bad), which are rendered using JLabel inside `JOptionPane.showMessageDialog`.
- There is also a String topic for each exercise, but it is not recorded in the class for the individual exercise; rather, it is recorded in the `topicNodeString` in the `TopicBrowserPanel` class.

Each exercise is instantiated for use by `FormGeneratedContentPanel`, which generates a JPanel and components used in `ExercisePanel` under the Practice tab's "Your work" section.

### FormGeneratedContentPanel (FGCP)

The `FormGeneratedContentPanel` class (a.k.a. FGCP), declared as a subclass of JPanel, renders the C form for each exercise by converting the `Object[][] lineArray` of an exercise into a JPanel containing JLabels for static text `Strings` and a `JComboBox<String>` for each `Choice[]`. The resulting JPanel is then displayed by `ExercisePanel`. FGCP also handles the grading of the form.

Each row of the exercise's `lineArray` corresponds to a line of the C form. Lines are rendered by FGCP as individual JPanels stored in `ArrayList<JPanel> linePanelArray`. Each element of `linePanelArray` is then added and arranged using a Y\_AXIS-BoxLayout layout manager into the JPanel returned by FGCP's constructor.

The `lineArray` is parsed using the following steps:

- For each line in `lineArray`:
  - Add a new JPanel to the `linePanelArray`
  - Set the layout of the just-added JPanel in `linePanelArray` to a left-justified FlowLayout: this gives the appearance of the C form's content being left-justified. Note that the most recently created JPanel is accessed using `linePanelArray.get(linePanelArray.size()-1)`, i.e. the index is calculated using `linePanelArray.size()-1`.
  - For each segment (i.e. an element of a row of the `lineArray`):
    - If the segment is a `String`, then a JLabel is constructed using the segment (casted to `String`) as its text, and then added to the most recently created JPanel in `linePanelArray`.
    - Otherwise, if the segment is a `Choice[]`, do the following:
      - Find the correct `Choice` and record the value in `getChoiceString()` in `ArrayList<String> answerArray`: this is done by examining each `Choice c` in the segment, and if `c.getChoiceIsCorrect` returns `true`, `c.getChoiceString()` is added to `answerArray`. The program assumes there is only one correct `Choice` per `Choice[]`. By recording the `getChoiceString()` in `answerArray`, the program can grade the user's selections in the C form more easily, and without referring back to the original `exerciseTemplate`'s `lineArray`.
      - Create a new `JComboBox<String>` using the `Strings` for each `Choice` in the segment. The static method `exercise.ExerciseTemplate.getChoiceStrings()` is used to retrieve the choices as an `ArrayList<String>` required by the constructor for `JComboBox<String>`. Add the new `JComboBox<String>` to `questionComboBoxArray`, which is used in grading the form.
      - Set the selected item index of the `JComboBox<String>` to `-1`: this sets the C form choices to be blank (unselected) by default without needing to define a separate empty choice.
      - Add the `JComboBox<String>` to the most recently created JPanel in `linePanelArray`.

FGCP grades the form by comparing the selected item (a `String`) for every `JComboBox<String>` in `questionComboBoxArray` to the corresponding `String` in `answerArray`. If there selected item does not match the answer, the grade is immediately returned as `false`; otherwise, if no incorrect choices are found, the grade returned is `true`.

# Modifications

This section describes how to modify the existing PPA4C product, specifically by adding an exercise, and briefly discusses the ideas the authors have left for future development.

### Creating an exercise

Content for an exercise can be easily added to PPA4C. The description and feedback are composed using an HTML editor, or possibly a word processor with HTML exporting. An exercise class is then added to the program to define the C form for the exercise and integrate the resources for the description, pseudocode, and feedback.

First, create a directory in src/resources named after the topic. Use

Content:

Create an HTML file using the following outline for the description. Save the description

Pseudocode

Feedback

Integrating content & C form

Create a class in the exercise package called Exercise_Name_.java, replacing _Name_ with the exercise topic in as few words as possible, e.g. ExerciseIfElse.java.

Declare the ExerciseName class using the following:

```java
package exercise;

public ExerciseName extends ExerciseTemplate {}
```

Create a constructor (without arguments) for the exercise:

```java
public ExerciseName() {…}
```

Add the `setLineArray()` method, with a new instance of an anonymous `Object[][]`, initialized using `{ { },{ },…,{ } }` as its argument:

```java
setLineArray(

new Object[][] {

{ }, //line 1

{ }, //line 2

…,

{ } //line n

}//end initializer for Object[][]

);//end setLineArray()
```

In each nested `{}`, declare either anonymous `String` literals or anonymous `Choice[]` as its elements:

```java
{ "<html><code>#include &lt;stdio.h&gt;</code></html>" }, //line 1

{ "<html><code>int main(void) {</code></html>" }, //line 2

…

// Line 3: array of segments (object[][] and string)

{ "<html><code>&#09;</code></html>",

// question: array of [string/correct answer][choice] -- EXACTLY ONE (1) CHOICE IS true!

new Choice[] {

new Choice("<html><code>scanf</code></html>", false),

new Choice("<html><code>printf</code></html>", true) },

"<html><code>(\"Hello world!\");</code></html>" }, //end line 3

…
```

Note that to add indents with tabs, using `"&#09;"` (the HTML equivalent of `'\t'`) is possible, but it causes the rest of the string does not get rendered (for some reason). The straightforward workaround is to add a new string (corresponding to a new JLabel) to continue the line.

Set the paths for the content files:

```java
setDescriptionPath("resources/topic/Description.html");

setPseudocodePath("resources/topic/Pseudocode.txt");

setGoodFeedbackPath("resources/topic/GoodFeeback.html");

setBadFeedbackPath("resources/topic/BadFeedback.html");
```

The icons for the feedback dialogs can optionally be set to a custom image:

```java
setGoodIconPath("resources/topic/goodicon.png");

setBadIconPath("resources/topic/badicon.png");
```

If either these methods are not used, then the icon defaults to "Information" (circled 'i') for good feedback and "Error" (stop sign) for bad feedback.

Add the exercise to the tree in `TopicBrowserPanel`:

```java
tempNode = new DefaultMutableTreeNode(new Topic("Topic Name", exercise.ExerciseName.class.getName())); //create leaf node for exercise

topicNode.add(tempNode); //umbrella category for exercise

cRootTreeNode.add(topicNode); //add category to tree
```

Finally, test the exercise by running the program and verify that the content appears and the feedback is correct for each combination of choices.

### Ideas for future modifications

The following are some ideas the authors of PPA4C would have liked to implement to improve the project.

To improve the use of PPA4C in an educational setting, it would be useful for PPA4C to track user progress among the exercises, showing which exercises have been completed successfully and which are remaining from the topics browser. Additionally, for use in classrooms, it would be beneficial to instructors to include user management and grade reporting from PPA4C.

PPA4C currently provides a single hint for feedback in the case of incorrect responses, however the hint is intended for the general case or most likely mistake. It would be possible to provide additional hints to the user as well as show a specific hint based on the item missed.

PPA4C was developed in Swing, which was chosen due its familiarity among some of the authors and its widespread availability. Although Swing is still a widely supported GUI toolkit, many Java applications, including PPA4C, may benefit from being ported to a more modern toolkit, such as JavaFX. There were a number of known issues encountered while writing the program, and these may potentially be resolved by choosing a different toolkit.

Currently, PPA4C does not automatically adjust its UI for use on devices with high pixel density displays, and this might not be possible using Swing. Porting PPA4C to a more "DPI-aware" toolkit may be required.

Adding exercises to PPA4C could be made much easier with the addition of a WYSIWYG exercise creator.

Finally, more languages can be added to the Pseudocode Programming Assistant.

# Pseudocode spelling convention

Pseudocode (one word), pseudo code (two words), pseudo-code (hyphenated), and possibly other forms are all valid spellings, and are understood to refer to the same thing. For consistency, however, PPA4C uses the form pseudocode (one word).

# Logo and title text

The title text uses Helvetica and Times New Roman X pt. The flower logo is based on original hand drawn art which was then vectorized using Adobe Illustrator, and rendered as an animated GIF using Adobe Photoshop.

# References

This section lists nearly all of the resources used by the authors while developing PPA4C including those that are freely available online, such as specific tutorials for various Java and Swing features, as well as workarounds for a few issues encountered.

Code.org. (2015). Learn. Retrieved January 28, 2015, from [http://www.code.org/learn](http://www.code.org/learn)

Codecademy. (2015). Learn to code interactively. Retrieved January 28, 2015, from [http://www.codecademy.com/](http://www.codecademy.com/)

Deitel, P., & Deitel, H. (2010). Structured Program Development in C. In _C: How to program_(6th ed., p. 55). Upper Saddle River, N.J.: Pearson/Prentice Hall.

Khan Academy. (2015). Pseudo-code: becoming a better programmer. Retrieved January 28, 2015, from [https://www.khanacademy.org/computing/computer-programming/programming/good-practices/p/pseudo-code](https://www.khanacademy.org/computing/computer-programming/programming/good-practices/p/pseudo-code)

Oracle. (2015). "The Java tutorials." Retrieved April 28, 2015, from [https://docs.oracle.com/javase/tutorial/](https://docs.oracle.com/javase/tutorial/)

Oracle. (2015). "SwingAPIs and developer guides". Java documentation. RetrievedFebruary10, 2015, from [http://docs.oracle.com/javase/8/docs/technotes/guides/swing/index.html](http://docs.oracle.com/javase/8/docs/technotes/guides/swing/index.html)

(other docs refs)
