TBD Fill in with code
Following are the steps:
 
1.	Create a class library project with the attached CS file in it and build the assembly
a.	The project must reference the Interchange 3.4 DLLs as of today
b.	Build latest Interchange 3.4 and add references to latest DLLs
 
2.	Copy the assembly into the folder \bin directory of the Akumina.Interchange.Web project
 
3.	Change the unity.interchange.config file so that customized implementation is used instead of default one
a.	Include the assembly
E.g. Add line
<assemblyname="Name of the Assembly" />
 
b.	Include the namespace (currently it’s the existing namespace hence this is not required, use it only if namespace is changed)
E.g. Add line
<namespacename="New Namespace Name" />
 
c.	Replace the default processor service implementation (PeopleDirectoryUserProcessorService) with the customized implementation (E.g. DepartmentCheckUserProcessorService)
E.g. 
Old line = Default implementation
<registertype="IPeopleDirectoryUserProcessor"mapTo="PeopleDirectoryUserProcessorService" />
 
New line = Custom Implementation
<registertype="IPeopleDirectoryUserProcessor"mapTo="DepartmentCheckUserProcessorService" />
