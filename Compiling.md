Running builds of Yggdrasil requires the following:

* [.NET Framework 4](http://www.microsoft.com/en-US/download/details.aspx?id=17718)
* An Etrian Odyssey (EU/US) _or_ Sekaiju no Meikyuu (JP) ROM dump

A ROM dump of the game has to be provided by the user, created using their copy of the retail game, and the appropriate hardware and software.

For users interested in compiling Yggdrasil themselves, the following additional requirements apply:

* Visual C# 2010 Express (or higher)
* [Nini 1.1.0](http://nini.sourceforge.net/)
* Windows API Code Pack 1.1.0
* [MSBuild Community Tasks](http://github.com/loresoft/msbuildtasks)
* [Git command-line client](http://git-scm.com/)

Additionally, users may be required to fix the references to Nini and the Windows API Code Pack inside the solution, to point to the correct locations on their systems.
