The Dong's Audio and Video playback framework is developed in C++, edited and compiled using VS2019. The solution consists of 4 foundational library projects and one sample project. The four library projects are named mox, ffmo, amo, and vmo. The sample project is TestGraph, which uses MFC for the user interface and compiles into an executable file (exe).

The ffmo project requires configuration of the header and library file locations for RVB and FFmpeg. The specific steps are as follows:

# Add header files' location
In the "Solution Explorer" window, select the "ffmo" project, then right-click to bring up the context menu.

<img width="448" height="792" alt="image" src="https://github.com/user-attachments/assets/5c38f7a5-20fa-477c-b000-1b7862da4b49" />

Click "Properties" to display the Project Properties page window.

<img width="636" height="443" alt="image" src="https://github.com/user-attachments/assets/8c7127dc-793b-4a8b-a5e3-0447bfcbec85" />

Click the dropdown arrow button next to the "Include Directories" item in the right-hand table to expand the page.

<img width="331" height="72" alt="image" src="https://github.com/user-attachments/assets/7adb21f4-9fde-4055-baa5-3270e4a5caaf" />

Click the "Edit..." item to display the "Include Directories" window.

<img width="421" height="476" alt="image" src="https://github.com/user-attachments/assets/ebfd6aed-06c9-40c4-83a0-44b78e3781e6" />

In the top edit list, enter the directory path for the RVB library header files and the directory path name for the FFmpeg header files. After entering the information, click the "OK" button.

# Add library file directory
Return to or re-enter the "Project Properties" window.

<img width="637" height="445" alt="image" src="https://github.com/user-attachments/assets/1168cfcd-86c9-47c2-9026-429abedcfbed" />

Click the dropdown arrow button next to the "Library Directories" item in the right-hand table to expand the page

<img width="330" height="69" alt="image" src="https://github.com/user-attachments/assets/b7a45f3f-61b8-4dd6-b90f-b6eb803211e1" />

Click the "Edit..." item to display the "Library Directories" window

<img width="423" height="478" alt="image" src="https://github.com/user-attachments/assets/fdecf7fb-3d03-4445-870c-3c5b185bdf39" />

In the top edit list, enter the directory where the RVB library files are located and the directory where the FFmpeg library files are located. After entering the information, click the "OK" button.

# Submit Configuration Changes
In the "ffmo Property Pages" window, click the "OK" button to complete the headers and libraries path configuration.

<img width="787" height="546" alt="image" src="https://github.com/user-attachments/assets/e7656bfa-a190-45d6-b3f7-d9bd83fc0128" />

Please configure the other projects, including the sample project, by following the above process. However, note that these projects only need to be configured with the RVB library and its header files.

