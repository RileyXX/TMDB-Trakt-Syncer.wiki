## macOS: Creating a Shell Script to Run Multiple Python Projects at Once and Optional Steps for Opening Programs and Creating a Shortcut to Run On Demand From Desktop

This guide will walk you through the steps to create a shell script that can run multiple Python projects. Additionally, it includes optional steps for opening programs.

### Prerequisites

Before you begin, ensure the following:

- Python is installed on your system.
- The Python projects you want to run are installed and added to the system's PATH environment variable. Projects installed with pip are typically already added to the system's PATH environment variable.

### Steps

1. Open a text editor and create a new file called `run_projects.sh`.

2. Add the following lines to the file:

```shell
#!/bin/bash

python -m project1

python -m project2

python -m project3
```

   Replace `project1`, `project2`, and `project3` with the actual names of your Python projects. You can add as many lines as needed for each project.

3. Save the file.

4. (Optional) Steps to Open Programs:

   If you want to open programs (e.g. program1, program2, program3), add the following lines to the script.

```shell
open -a program1
open -a program2
open -a program3
```

   Replace `program1`, `program2`, and `program3` with the actual names of the programs.

5. Make the Script Executable:

   Open a terminal and navigate to the directory where the script is saved.

   Run the following command to make the script executable:

   ```shell
   chmod +x run_projects.sh
   ```

6. Create a Folder in Desired Location:

   - Open Finder and navigate to the desired location where you want to create the folder (e.g., `/Users/YourUsername/Projects`).
   - Right-click in the desired location and select "New Folder".
   - Name the folder "Run Projects" (or any desired name).

7. Move the Script to the Folder:

   - Open another Finder window and navigate to the directory where the `run_projects.sh` script is saved.
   - Drag the `run_projects.sh` file into the "Run Projects" folder created in the previous step.

8. Create a Shortcut on the Desktop:

   - Navigate to the "Run Projects" folder in Finder.
   - Right-click on the `run_projects.sh` file within the "Run Projects" folder.
   - Select "Make Alias".
   - A shortcut with the name "run_projects.sh alias" will be created.
   - Drag the shortcut to the desktop.

9. Run the Script:

   - Double-click the shortcut on the desktop to execute the script.
   - The script will run in the terminal, executing the specified Python projects (and opening programs if included).

That's it! You have successfully created a shell script to run multiple Python projects on macOS, and created a shortcut on the desktop for easy execution of the script. The "Run Projects" folder can be created in any desired location on your system.

## macOS: Auto-Running a File on Login, Once per Day, or Hourly using launchd

This guide will walk you through the steps to configure launchd to automatically run any file on login, once per day, or hourly.

### Steps

1. Open a text editor.

2. Create a new plist file with the following content:

   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
   <plist version="1.0">
   <dict>
       <key>Label</key>
       <string>com.example.yourfile</string>
       <key>ProgramArguments</key>
       <array>
           <string>/path/to/your/file.sh</string>
       </array>
       <key>RunAtLoad</key>
       <true/>
       <!-- For once-per-day execution, uncomment the following keys and set the desired time -->
       <!--
       <key>StartCalendarInterval</key>
       <dict>
           <key>Hour</key>
           <integer>0</integer>
           <key>Minute</key>
           <integer>0</integer>
       </dict>
       -->
       <!-- For hourly execution, uncomment the following key -->
       <!--
       <key>StartInterval</key>
       <integer>3600</integer>
       -->
   </dict>
   </plist>
   ```

   Replace `/path/to/your/file.sh` with the actual path to the file you want to run.

3. Save the plist file with a descriptive name and the `.plist` extension, for example, `com.example.yourfile.plist`.

4. Open a terminal.

5. Move the plist file to the `~/Library/LaunchAgents` directory by running the following command:

   ```shell
   mv /path/to/com.example.yourfile.plist ~/Library/LaunchAgents/
   ```

   Replace `/path/to/com.example.yourfile.plist` with the actual path to your plist file.

6. Load the plist file using the `launchctl` command:

   ```shell
   launchctl load ~/Library/LaunchAgents/com.example.yourfile.plist
   ```

   Replace `com.example.yourfile.plist` with the actual filename of your plist file.

7. The file will now run automatically on login, once per day, or hourly according to the specified configuration.

That's it! You have successfully set up launchd to auto-run a file on macOS.
