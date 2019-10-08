# History of the Desktop GUI
In this paper and subsequent source code I present a method and model for achieving a
high performance completely binary interface for a document object model. The result of
this research is a combination of over twenty years of experience using different GUI
frameworks, c and c++.

From the invention of the personal computer in the early eighties, the main forefront
winner from the series of computers was the IBM personal computer. The first type of
operating systems were command line based ones. Unix, CPM, PC/DOS and MS DOS
provided the capability for many small businesses in the industry to perform data
processing. However many found their interface difficult to use.

Through the progression of science, forms of graphic desktop operating systems
provided users with the ability to use them easily. During this era a new device was
invented called the mouse also known as a HID (human interface device). The first
mouse operated using the rs232 serial port as its communication mechanism.

In the development of the operating system desktops that use graphical front ends,
many of them employ "under the hood" the use of a message queue. In this, a routine
consumes each of the messages while the application program intercepts conditionally
a particular message. Most HID devices issue what is known an interrupt which
executes a routine pointed to by the IVT (interrupt vector table). For example the press
of a key, the click of the mouse button or a painting region request are transposed into a
unique message identifier to which is dispatched to the message handling routine for
the application window message consumer. These concepts are used as the basis for
many operating system desktops such as X11, Microsoft Windows, and the Apple
Macintosh.

Yet as the progressive complexity of the user interface expanded, the programming
concepts and requirements gave developers daunting codebases to manage. Microsoft
and Apple Macintosh took the lead with their component technology. ActiveX also
known as OCX controls provide a discoverable interface and react to internally event
messages and attribute modifications. In this, they each have their very own message
handler. These components provide well tested user interface technology users are
accustomed to. CUA or common user acceptance is the concept name this is known as.
Most importantly, this gives the developer more time to focus on business logic.

In the late nineties, the web browser made an appearance as a means of document
viewing with a few nice interface design events. The format of HTML gave writers and
engineers an easy method of describing text content and forms to be submitted to a
web server. The transmission of this data typically uses HTTP over the tcp/ip protocol.
Browser programs due to their network nature had to be run within a sandbox so to
speak to reduce the transfer of the computer virus. Their access to local computer
resources is limited. The market progression also has brought more limitations such as
allowable JavaScript AJAX communication.

Much of the development in the industry shifted to browser applications. Therefore most
focuses failed in delivering truly inventive native desktop technology since most
developers became web technologist. Meaning the application architecture for native
desktop processing remains a verbose and steep curve. This leaves a tactical hole
within the desktop market.

The architecture and flexibility of the W3C's web browser document object model
design, the capabilities in layout, ease of implementation and presentation quality far
exceed the capabilities according to coding complexity of a typical C++ Windows or Mac
native desktop program.

After studying all of these technologies that transpired for over twenty five years, I was
overwhelmed with the fact that modern GUI desktop designs are still using the
antiquated message mode instead of a document approach. With most intellectual
property and UI designs being advanced within the browser, some developers have
sought to incorporate the web browser as a part of the display for applications. I was
aghast at the size and performance of these applications. As well, for laptops these
applications can reduce battery life significantly. Meaning less portable work can be
performed. Experience estimates the time to about a third compared to a native
application. I decided to rework all of these technologies into the C++ language syntax
for value.

The C and C++ language has been around for numerous years. It is the main
development language which any modern tool uses as its base to create even fourth
generation languages. Javascript engines, the browser's internal language, is a c++
component. Typically with fourth generation languages, many of the documents such as
HTML and subsequent CSS visual classification formats have to be parsed and
interpreted. These technologies led to the invention of the JIT, which is the just in time
compiler.

The JIT is a type of compiler that resides within the web browser or android phone that
translates the fourth generation language’s logic and data layers to machine code. 
LLVM is one of the most advanced compiler technologies in existence yet most JIT
engines employ their very own mechanism. Oracle JRE is an example, Android uses a
technology called ART, while Microsoft uses MSIL for dot net.

C++ is a high performance language that is compiled to machine code for a specific
machine architecture. With the newer forms of the c++ syntax being dedicated to be
easier to use, memory management, index searching, and array traversal are issues
handled both in rapid description and at a better production ratio as far as execution
time. In this, processor specific functionality such as Intel L1, L2 caches, branch
prediction, function calling mechanisms, loop unrolling, inlining of small routines,
address offset encoding sizes and other performance enhancing algorithms are
managed more efficiently by a native compiler such as the LLVM BC format. These
important low level attributes may be overlooked due to the JavaByte code or MSIL
abstraction level and necessity of JIT performance. Some advanced implementations
such as google chrome do perform well at optimizations but often lack native memory
usage and data structures because of JavaScript and browser architecture. C++
provides a closer to hardware approach in its dialect and STD architecture.

Additionally, the C++ standard library, floating point expression evaluation, expression
reduction and predicted linear memory management of structures and data types are
faster due to the pure native execution and other optimising compiler algorithms.
Recently with the additional registers in 64bit processors, less spill or memory swapping
occurs. JIT technology may also overlook some of these machine code execution
paradigms due to language features found in web technology.

In embedded technology the operating program is usually not sent over a network and
hence compiled binaries are the execution stack. The c++ GUI syntax Template Dom
provides this rapid development technology for a completely binary system. Perfect for
ROM and native desktop development.