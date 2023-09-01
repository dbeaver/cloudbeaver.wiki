# Table of contents: 
1. [Overview](#overview)

# Overview
Team Edition has integration with the Git version control system. You can keep your project scripts, diagrams, datasets, connection configurations, bookmarks, and other data in a Git repository.

# Git configuration

### Enable Git services
Firstly, in order for you to be able to configure git, you need to enable git services.
For this:
* go to the Administration menu
* enable `Git` services in the `Server configuration` tab.
* save server configuration
<img width="1439" alt="image" src="https://github.com/dbeaver/cloudbeaver/assets/23139328/dc5bb3fb-d6e1-4d3d-986f-3720df8d15cd">

### General Git settings
Now, you need to set the global git settings and set up the credentials of the technical user of your git service.
These credentials will be used to access your repositories.

* open the `Git settings` tab
* enter the technical user's username
* enter the technical user's password
* enter the technical user's email
* save configuration

### Project Git settings
Each project has its own git settings and is configured separately.
To configure project:
* go to the `Projects` tab
* select an existing project or create a new one
* open `Git` tab in the project settings
* set up git parameters:

| Parameter | Description |
|-------------------------|------------------------------|
| Enabled| Enable/disable git integration for the project |
| Repository URL | Link to your remote repository |
| Branch name (optional)| The name of the branch that will be used to save all changes in the project. If no branch is specified, the default branch specified for the repository will be used. !!!WARNING!!! application does not automatically create branches, if you want to use a branch other than the default, you must create it by yourself in the remote repository, and only then specify it in the project configuration|
| Data to sync with git | Select the data you want to store in your repository, non-selected types will be ignored and only stored inside the resource manager file system |


<img width="1438" alt="image" src="https://github.com/dbeaver/cloudbeaver/assets/23139328/a5607c95-6446-4b82-9bcb-bf58bb9bb1fe">

