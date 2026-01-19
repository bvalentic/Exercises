# bash and CLI Exercises

---

## Basic Commands

📂 File & Directory Navigation
These commands help you move around and see where you are in the file system.
| Command | Description | Example Usage |
|---|---|---|
| pwd | Print Working Directory. Shows the full path of your current location. | pwd |
| ls | List directory contents (files and folders). | ls |
| ls -l | List contents in a long format, showing permissions, owner, size, and date. | ls -l |
| ls -a | List all contents, including hidden files (which start with a dot, e.g., .bashrc). | ls -a |
| cd | Change Directory. Moves you into a different folder. | cd Documents |
| cd .. | Moves you up one level to the parent directory. | cd .. |
| cd ~ | Moves you to your home directory. | cd ~ |

📝 File Management
These are the commands for creating, copying, moving, and deleting files and folders.
| Command | Description | Example Usage |
|---|---|---|
| mkdir | Make Directory. Creates a new folder. | mkdir new_project |
| touch | Creates a new, empty file or updates the timestamp of an existing one. | touch notes.txt |
| cp | Copy files or directories. | cp file1.txt file2.txt |
| mv | Move or rename files/directories. | mv old_name.txt new_name.txt |
| rm | Remove (delete) files. Be careful—this is permanent! | rm old_file.txt |
| rm -r | Remove a directory and all its contents recursively. Use with caution! | rm -r folder_to_delete |
| cat | Catenate and print file contents to the terminal. Useful for viewing small text files. | cat config.txt |
| less / more | View file content one page at a time. Use q to quit. | less large_log_file.log |
| head | Displays the head (first 10 lines by default) of a file. | head file.txt |
| tail | Displays the tail (last 10 lines by default) of a file. | tail -n 5 log.txt |

🛠️ Essential Utility Commands
| Command | Description | Example Usage |
|---|---|---|
| man | Displays the manual page for a command, providing detailed documentation. | man ls |
| grep | Search for a specific text pattern within files. | grep "error" log.txt |
| ` | ` (Pipe) | Takes the output of one command and uses it as the input for the next command. |
| echo | Prints text or variables to the terminal. Often used with redirection. | echo "Hello World" |
| > (Redirection) | Redirects the output of a command to a file, overwriting it. | ls > file_list.txt |
| >> (Append) | Redirects the output of a command to a file, appending it to the end. | echo "New line" >> file_list.txt |
| history | Shows a list of previously executed commands. | history |
| clear / cls | Clears the terminal screen. | clear |

⚙️ System and Process Commands
| Command | Description | Example Usage |
|---|---|---|
| ps | Report a snapshot of the processes currently running. | ps aux |
| top | Display real-time system resource usage (CPU, memory, processes). | top |
| kill | Send a signal (often to terminate) a running process, usually using its PID (Process ID). | kill 1234 |
| chmod | Change file mode (permissions). This uses numeric or symbolic codes to set read, write, and execute permissions. | chmod 755 script.sh |
| chown | Change file ownership (user and/or group). Requires superuser privileges. | chown user:group file.txt |
| sudo | Super User Do. Executes a command with elevated (administrator) privileges. | sudo apt update |

Keyboard Shortcuts
Finally, a few indispensable keyboard shortcuts:
 * Tab: Auto-completes commands, file names, or directories. Pressing it twice often shows possible completions.
 * Ctrl + C: Interrupts or cancels the currently running command.
 * Ctrl + L: Clears the screen (same as clear).
 * Up/Down Arrow: Cycles through your command history.

---

## Example Tasks

Five structured example tasks that integrate the basic commands discussed above, designed to simulate common workflows.

🚀 5 Practice CLI Tasks

Task 1: Project Setup and Basic File Management
This task simulates setting up a new project structure.
| Step | Command(s) to Use | Goal |
|---|---|---|
| 1 | cd ~ | Ensure you are starting in your home directory. |
| 2 | mkdir my_first_project | Create a new directory for your project. |
| 3 | cd my_first_project | Change into the new directory. |
| 4 | touch index.html styles.css main.js | Create three empty files needed for a basic web project. |
| 5 | mkdir assets | Create a folder to hold images or other assets. |
| 6 | ls -l | List the contents to verify the structure (folder, files, permissions). |
Verification: When you run ls, you should see assets, index.html, main.js, and styles.css.

Task 2: Viewing, Copying, and Renaming
This task practices inspecting files and manipulating them.
| Step | Command(s) to Use | Goal |
|---|---|---|
| 1 | echo "Project initialized on 2025-01-01" > README.md | Write a simple line of text into a new README.md file (using redirection >). |
| 2 | cat README.md | Print the contents of the file to the terminal to confirm the text. |
| 3 | cp README.md NOTES.txt | Create a copy of the README.md file and name the copy NOTES.txt. |
| 4 | mv NOTES.txt assets/ | Move NOTES.txt into the newly created assets directory. |
| 5 | ls assets/ | Check the contents of the assets directory to verify the file was moved. |
Verification: The assets directory should now contain NOTES.txt.

Task 3: Searching and Filtering with Pipes (|)
This task introduces the powerful concept of piping the output of one command to the input of another, often combined with grep for searching.
| Step | Command(s) to Use | Goal |
|---|---|---|
| 1 | ls -l | Get a long listing of all files and folders in your project. |
| 2 | `ls -l | grep "html"` |
| 3 | history | Print your command history. |
| 4 | `history | grep "mkdir"` |
Verification: Step 4 should output the line number and the command mkdir my_first_project.

Task 4: Cleaning Up (Careful Deletion)
This task focuses on safe deletion using rm and rm -r.
| Step | Command(s) to Use | Goal |
|---|---|---|
| 1 | rm main.js | Remove the individual main.js file. |
| 2 | rm README.md styles.css | Remove two files at once. |
| 3 | rm -r assets | Remove the assets directory and all its contents recursively. |
| 4 | ls | Check the directory contents. |
Verification: After Step 4, the my_first_project directory should only contain the empty folder index.html (if you didn't delete it in step 2) and any hidden files (like .DS_Store on Mac), but not assets, main.js, README.md, or styles.css.

Task 5: Permissions and System Info
This task explores how to view and modify file permissions.
| Step | Command(s) to Use | Goal |
|---|---|---|
| 1 | touch script.sh | Create a dummy file that you want to be executable. |
| 2 | ls -l script.sh | View the initial permissions. It should NOT have an x (execute) for the owner. |
| 3 | chmod +x script.sh | Add the x (execute) permission for the owner and group. |
| 4 | ls -l script.sh | View the updated permissions. The owner column should now show -rwx. |
| 5 | pwd | Show your current location (full path). |
| 6 | cd .. | Go up one level (back to your home directory). |
| 7 | rm -r my_first_project | Clean up by deleting the entire project folder. |
Verification: After Step 4, the permission string for script.sh should be similar to -rwxr-xr-x.

---


