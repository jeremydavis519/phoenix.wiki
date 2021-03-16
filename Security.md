Security in Phoenix is designed to be fine-grained, convenient for the user, and almost entirely invisible to the programmer.

(Note: At time of writing, none of this is implemented yet. Things are likely to change.)

## The Model

An "agent" is a process or a user. Every agent has a set of permissions, and the root user has all permissions. This is distinct from the models used by Linux and Windows, where only users have permissions and each process acts with the full authority of whichever user runs it.

Instead, when a process begins execution, its permissions are equal to the intersection of the permissions of its parent process (or of the user, in the case of a process with no parent) and the permissions explicitly assigned to it by its parent. The root user has all permissions.

There are a few operations that can be done without any permissions, such as using the standard input and output streams. But accessing any file, the network, a physical device, etc., as well as anything that could identify the user, requires a permission specific to the action and its object.

## As Seen by the User

If a program already has permission to do everything it attempts, the security system is invisible to the user. But if a program attempts to do something it currently lacks permission to do, one of the following things happens:

* If the user has the permission that the program needs, the shell (which has permission to copy permissions from the user to a process) tells the user what the process has attempted to do and asks whether it should be allowed to do it, and whether the permission is for just this one instance, for a certain period of time, until the process exits, or for as long as the program is installed on the machine. This allows the user to make an informed decision rather than blindly trusting the program to do what it says it will.
* If the user does not have the permission that the program needs, the shell does not produce a prompt. Instead, the operation simply fails as if the user had refused the request.

## As Seen by a Userspace Programmer

Any userspace program can be written as if it had full access to all system resources. The program never needs to request permission before performing an operation. Instead, it can simply attempt the operation as if it already had permission. If the user refuses to grant permission, the operation will fail.