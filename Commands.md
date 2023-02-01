# Commands
This is a complete list of SphereOS commands.
## General
about - Show information about SphereOS.

asyscfg - Apply SysCfg changes.

clear - Clear the screen.

crash - Forcefully trigger a crash.

echo [text] - Print to the console.

help - Show a list of commands.

hist - View your command history.

histc - Clear the shell's command history.

license - View software licences.

logs - Show recent log messages. _(Admin only)_

lsproc - List all processes.

name [name] - View or set the system name.

pci - Show a list of installed PCI devices.

rs [file] - Run a script or the RiverScript REPL.

sysinfo - Show system information.

wd - Print the working directory.
## Files
al &lt;file&gt; &lt;text&gt; - Append a line to a file

audit &lt;path&gt; - List who can access a path.

cat &lt;file&gt; - Read a file.

cd &lt;dir&gt; - Change the working directory.

cp &lt;src&gt; &lt;dest&gt; - Copy a file.

del &lt;file&gt; - Delete a file.

edit &lt;file&gt; - Edit a file.

ff &lt;file&gt; &lt;query&gt; - Find lines in a file.

fsinfo - Show volume information.

ls - List files and directories.

mkdir &lt;name&gt; - Create a directory.

mkhome &lt;username&gt; - Create a home directory for a user. _(Admin only)_

mv &lt;src&gt; &lt;dest&gt; - Move a file.

rmdir &lt;name&gt; - Delete a directory.

touch &lt;file&gt; &lt;dest&gt; - Create a file.
## Games
hangman - The classic guessing game.
## Network
cloudchat - Start CloudChat. _(Not available in v0.1.9 Preview)_

ip - Get the PC's private IP address.

ping &lt;ip&gt; - Ping an IP address.

resolve &lt;domain&gt; - Find the IP of a domain.
## Power
reboot - Reboot your PC.

shutdown - Shut down your PC.
## Time
clock - Show a live clock.

date - Show the current date and time.
## Users
adduser &lt;username&gt; - Add a new user. _(Admin only)_

admin &lt;true/false&gt; &lt;username&gt; - Set or remove a user as an admin. _(Admin only)_

broadcast &lt;message&gt; - Broadcast a message to all users. _(Admin only)_

deluser &lt;username&gt; - Delete a user. _(Admin only)_

lock - Lock your PC.

logout - Log out of SphereOS.

lsuser - List all users on the system.

pass - Change your password.

send &lt;user&gt; &lt;message&gt; - Send a message to another user on the PC.

su &lt;user&gt; - Switch to a specific user.