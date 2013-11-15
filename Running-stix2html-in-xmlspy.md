Here are the steps I followed:

 1. Get the current release of stix_to_html
   1. make the directory c:\stix
   1. cd c:\stix
   1. run "git clone https://github.com/STIXProject/Tools.git"
   1. cd Tools
   1. run "git checkout stix_to_html-v1.0b2a"

 1. Open XML Spy
 1. Close the default sample project (Project -> Close)
 1. Project -> New Project
 1. Project -> Save Project As
   1. navigate to c:\stix\Tools\stix_to_html, then choose the name "stix_to_html_xml_spy_project"
 1. Right click on the project and choose "Add Files"
   1. Navigate to c:\stix\Tools\stix_to_html
   1. Select all files and directories, then unselect 1) dev_sandbox, 2) doc, and 3) examples [it probably wouldn't hurt to add them, but I didn't].
   1. Make sure you have all the other files including the images directory.
   1. Click "open"
 1. Right click on the project and choose "Add Files" again
   1. Navigate to c:\stix\Tools\stix_to_html\examples (or your own directory of stix xml files)
   1. Select the xml files (in the examples directory two of them are xml files, the other two are html output and can be ignored)
   1. Click "open".
 1. Project -> Save Project
 1. Right click on one of the xml files, say "STIX_Phishing_Indicator.xml"
   1. Choose "XSL Transform"
   1. Click on the "Window" Button (this allows you to easily pick the file from open windows or files in the project)
   1. Choose "stix_to_html.xsl" (it'll be listed under "XSL Files")
   1. Then say "ok" in the File Transform dialog box and it will run the transformation.
 1. Now the html output will pop up in the output pane as a new file "XSL Output.html".  This will be in html preview mode (I'm assuming it uses the Internet Explorer rendering engine, but that's just a guess).
   1. From what I can see this looks great! The SVG icons show up! All the expandable content works!
