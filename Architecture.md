# File lists

Dir uses a simple hierarchy of fragments to present and allow users to interact with files. Each layer in the hierarchy adds slightly more functionality. Here are the most important fragments in the app. 

* FileListFragment: A simple fragment that shows the contents of a directory. Handles scanning/loading/empty views, storage access permission grants (>= Marshmallow) and updating when the relevant preferences change. 
* SimpleFileListFragment: Builds on top of FileListFragment and handles navigation and file actions. It's responsible for item actions (currently via a CAB), the navigation animations, opening files and controlling the path bar contents. 
* PickFileListFragment: Builds on top of SimpleFileListFragment. It adds UI and extends functionality to allow the user to pick a file or directory. Used by the IntentFilterActivity, when selecting a file/directory has been requested by another app. 

# Activities

Activities are mainly used to differentiate between entry points to Dir and are effectively fragment coordinators. The most important activities are:

* FileManagerActivity: The main entry point of the app. Presents the normal navigation and management UI, as well as the side nav and top level actions like search. 
* IntentFilterActivity: Entry point for all secondary intents. It reads the intent, resolves any additional data the fragments might need and finally shows the right fragment for the task.

# File Operations

Any operation on files (copy, delete, etc) should be wrapped in a subclass of FileOperation, to allow transparent handling of external storage access permissions checks and grants. 

This class can be coordinated by a FileOperationRunner instance, which takes care of running the operation, checking the reason for success or failure, asking the user for write access if needed and retrying if permission has been granted. FileOperation exposes a simple interface so implementors of new operations only need to worry about executing the operation and displaying the status to the user, while still using the same, well-tested runner. 