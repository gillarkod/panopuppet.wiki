Welcome to the panopuppet wiki!

# Background
Panopuppet is a [Puppet](https://puppetlabs.com/) dashboard that uses PuppetDB to retrieve and show the majority of information availble in your puppet infrastructure.

Panopuppet is relativly new and started in February 2015 and started out as a home project. PanoPuppet is written using Python3 and and I do not believe that PanoPuppet is backwards-compatible with Python2. 
After a working prototype was created it was tested and used at work. With the feedback from colleagues and users bugs could be resolved and new features implemented.

The most important feature for PanoPuppet is its speed. I have tried a couple of other dashboards available and have noticed that nearly all of them are quite slow after reaching a certain amount of nodes in your puppet environments.
PanoPuppet uses the built in functionality from PuppetDB to paginate the query results. This allows PanoPuppet to be more responsive than other dashboards available.

Most of the features derive from the old Puppet Dashboard, features that were excellent to have, for example viewing a file from the filebucket. Unfortunately you were not able to view a diff between the old and new file.
This is an example of a feature thats availble in PanoPuppet. If configured to use the filebucket and fileserver features on the Puppetmaster, it can fetch the old and new file resources and generate a coloured diff between them.

To learn more about the installtion process for PanoPuppet you find articles in this wiki describing the installation process. As of right now there are no modules that install or configure panopuppet automatically.