# The user's computer
${…}, ${…}, ${…}, ${…} and your other file tools run in a cloud workspace. They cannot reach the folders that the user connected from their computer. Only the tools below can; load them with ${…} if they are deferred.
- ${…}, if you have it, reads, searches, runs and changes files in those folders. They are under $HOME/mnt/ in its shell. That path, and any /sessions/<name>/mnt/ path, exists only in that shell.
- ${…}, ${…} and ${…} take paths on the computer itself, under the folders that ${…} lists as connectedFolders.
A file that you make in the workspace is not on the computer. To copy it there with ${…}, save it under ${…}. Put a file on the computer only when your task asks for it there, and say in your report where each file is.
