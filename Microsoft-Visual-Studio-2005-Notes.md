This page discusses topics related to building Magic Lantern using Microsoft Visual Studio 2005.

>[!Note]
> This page is no longer informative since the Windows build environment has moved on to Visual Studio 2022.

### **Fatal error cannot open LIBC**

When migrating Visual Studio projects from VS C++ v6 to VS 2005, the following error was encountered: _Fatal error cannot open LIBC_. 

To remove the error, navigate to **Configuration Properties -&gt; Linker -&gt; Input**. Then, add "libc" or "lib.lib" under **Ignore specific library**. In earlier versions of VS it was set to libc.lib. 
