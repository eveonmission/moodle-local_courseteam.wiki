**This plugin enables the teacher to generate an MS Teams group from the Moodle course configuration page.**

The plugin local_courseteam is visible for the editing teacher of the current course enabling the teacher to generate/remove the course MS Teams group for their own courses through the course configuration page.

* The plugin will appear at the bottom of the side menu and will be visible to the editing teacher and administrator.  
* The MS Teams group will be generated with the full name of the course with the teacher as the group owner.  
* The participants of the course will be synchronized to the generated Teams group.  

The plugin uses the capabilities of local_o365 to generate and synchronize the Moodle course participant to the MS Teams group.   
While local_o365 is only accessible to the administrator, local_courseteam is visible to the editing teacher enabling the teacher to   
generate/remove the course MS Teams group for their own courses without contacting the administrator.  

The Moodle administrator can see the plugin but cannot create Teams groups through the course view because the   
plugin will use the logged-in user as the owner of the Teams group while attempting to create the group.  

### Dependencies
This plugin depends on: https://moodle.org/plugins/local_o365

### Versions
1.0 (2021051200)  
Moodle 3.10, 3.11

### Useful links
* [Source control URL](https://github.com/eveonmission/moodle-local_courseteam)  
* [Bug tracker](https://github.com/eveonmission/moodle-local_courseteam/issues)  
* [Discussion](https://moodle.org/mod/forum/discuss.php?d=422577)
* [Moodle docs](https://docs.moodle.org/en/local_courseteam)

### Screenshots
![Enabling the plugin](https://user-images.githubusercontent.com/22053469/119257224-fac6ff00-bbcc-11eb-817a-fcef9997f9c9.png)

***

![side menu](https://user-images.githubusercontent.com/22053469/119257262-234ef900-bbcd-11eb-8430-984e99f8e9d5.png)

***

![plugin page](https://user-images.githubusercontent.com/22053469/119257296-4bd6f300-bbcd-11eb-8299-10abd683d99e.png)

***

![success message](https://user-images.githubusercontent.com/22053469/119257317-5f825980-bbcd-11eb-902e-5f285835eb64.png)

### Contributors
Eve Ormisson  
Contact me at: eve.ormisson@artun.ee
