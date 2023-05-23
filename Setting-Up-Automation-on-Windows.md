## Auto-running a file on login, once per day, or hourly using task scheduler (background execution)

This guide will walk you through the steps to configure Windows Task Scheduler to automatically run any file on login, once per day, or hourly, ensuring it runs in the background without displaying a prompt window.

### Steps

1. Place the File:
   - Place the file you want to run in a specific location on your computer. For example, you can create a folder called "AutoRun" in your user directory and place a filed called "AutoRun.bat" or "AutoRun.py" inside it.

2. Open Task Scheduler:
   - Press `Win + R` to open the "Run" dialog box.
   - Type `taskschd.msc` and press Enter. This will open the Task Scheduler.

3. Create a New Task:
   - In the Task Scheduler window, click on "Create Task" in the right-hand pane.

4. Configure the Task:
   - Provide a name and description for the task (e.g., "AutoRunFile").
   - Choose "Run whether the user is logged on or not" for executing in the background without a prompt window. Or choose "Run only when user is logged on" to display the prompt window.
   - Select "Trigger" and choose "At log on" for login-based execution.
     - (Optional) For hourly execution as part of "At log on":
       - Click "New" under "Actions".
       - Set the action as follows:
         - Action: Start a program
         - Program/script: Browse and select the file you want to run. Provide the full path to the file if it is located outside the system's PATH environment variable.
         - Start in: Provide the full path to the folder containing the file.
       - Click "OK" to save the action.
       - Set the desired "Delay task for" time to specify the interval between log on and executing the task.
   - (Optional) For once-per-day execution:
     - Select "Trigger" and choose "Daily".
     - Set the frequency to "1" and select the desired time of day to run the task.
   - Select the appropriate user account for which the task should run.
   - Under "Actions", click "New" and set the action as follows:
     - Action: Start a program
     - Program/script: Browse and select the file you want to run. Provide the full path to the file if it is located outside the system's PATH environment variable.
     - Add arguments (if necessary): Specify any additional arguments or parameters required by the file.
     - Start in: Provide the full path to the folder containing the file.
   - Configure any additional settings as needed (e.g., conditions, settings, etc.).
   - Click "OK" to save the task.

5. Test the Auto-Startup and Background Execution:
   - Select the task you created and click Run in the right side panel to test the setup.
   - Restart your computer to test the setup for login-based execution.
   - Alternatively, wait for the scheduled time to test the setup for once-per-day or hourly execution.
   - After login or at the scheduled time, the specified file should run in the background without displaying a prompt window. You can verify this by checking if the file executes as expected.

That's it! You have successfully set up Windows Task Scheduler to auto-run any file on login, once per day, or hourly as part of the "At log on" trigger, ensuring it runs in the background without a prompt window.

I apologize for the confusion. I will restructure the instructions to create a separate section for opening programs. Please find the modified version below:

Apologies for the confusion. Here's the modified version with a separate section for creating a shortcut with an icon:

## Creating a .bat file to run multiple Python projects or programs at once

This guide will walk you through the steps to create a `.bat` file that can run multiple Python projects or programs installed with path variables. Additionally, it includes optional steps for opening programs before execution.

### Prerequisites

Before you begin, ensure the following:

- Python is installed on your system.
- The Python projects or programs you want to run are installed and added to the system's PATH environment variable. Projects installed with pip are typically already added to the system's PATH environment variable.

### Steps

1. Open a text editor and create a new file called `run_projects.bat`.

2. Add the following lines to the file, replacing `project1`, `project2`, and `project3` with the actual names of your Python projects or programs. You can add as many lines as needed for each project or program.

   ```batch
   @echo off

   python -m project1

   python -m project2

   python -m project3

   ```

   If you want to open programs before running the Python projects, add the following lines to the `.bat` file, replacing `program1.exe`, `program2.exe`, and `program3.exe` with the actual paths to the programs you want to open. You can add as many lines as needed for each program.

   ```batch
   start "" "C:\path\to\program1.exe"

   start "" "C:\path\to\program2.exe"

   start "" "C:\path\to\program3.exe"
   ```

3. Save the file with a `.bat` extension, for example, `run_projects.bat`.

## Creating a Shortcut with an Icon

This section explains how to create a shortcut with an icon for easy on-demand execution of the `.bat` file from the desktop.

#### Steps

1. Right-click on the desktop and select "New" > "Shortcut".

2. In the "Create Shortcut" dialog, click "Browse" and navigate to the location of the `.bat` file you created.

3. Click "Next".

4. Provide a name for the shortcut, for example, "Run Projects".

5. Click "Finish".

6. Right-click on the newly created shortcut and select "Properties".

7. In the "Properties" dialog, click "Change Icon" and browse to select an icon file of your choice.

8. Click "OK" to save the changes.

Now you have a shortcut on your desktop that you can double-click to execute the `.bat` file and run your Python projects or programs (if included). The creation of a shortcut with an icon provides a convenient way to execute the `.bat` file on demand.

9. Run the .bat File:

   - Double-click the `.bat` file you created to execute it. This will run the specified Python projects or programs (if included) in the order specified.

That's it! By following these instructions, you have successfully created a `.bat` file to run multiple Python projects or programs at once, with the option to open programs before execution, and created a shortcut with an icon for easy on-demand execution from the desktop.