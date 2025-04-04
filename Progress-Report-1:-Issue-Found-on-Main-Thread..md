![Error](https://github.com/user-attachments/assets/53333a53-97ca-4b33-a6b4-7f05cc8be9e5)

This was found under ModManager.cs line 165, most likely caused by old FontLoader code not handeld well with the new TModLoader code. An exception of type 'System.NullReferenceException' occurred in FNA.dll but was not handled in user code: 'Object reference not set to an instance of an object.' I will continue to experiment different solutions to remedy these errors, most of the code looks fine. Current POI: Texture2D, Null, FNA.dll, and updating compatibility with TModLoader v1.4.4.9.

At this time I have acknowledged the MIT License and Copyright agreements, if any fix is applied, the project would still be almost entirely developed by Cyrillya and will still be authored as such.

Any further software documentation or data diagrams will help speed up the compatibility fork for the newest version of TModLoader.