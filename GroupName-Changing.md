![](https://proxy.spigotmc.org/83a5b75861c437d7b7e56d95e5cc7aa71a34cfad?url=http%3A%2F%2Ftechmods.de%2Fultrapermissions%2Fdefault%2Fheader.png)

# How to change the Name of a Group?


**!! You need to have UltraPermissions Connected to your MySQL to follow the next steps !!**

### 2 Commands to change all names.
[Commands](http://www.mediafire.com/file/493wq775eumy9pl/UltraPermissions_Changing_Names_Commands.yml)

## Steps to change the names.

1. Go to your MySQL and find the Tables of UltraPermission:

![](http://i.imgur.com/0il7w3G.png)

2. **Stop all your servers that are connected from UltraPermission to your MySQL**

3. You need to change the names in this Tables.

> _UltraPermissions_BungeePermissions._

> _UltraPermissions_Groups._

> _UltraPermissions_Permissions._

> _UltraPermissions_Users._

4. Click on one of the tables above.

5. Click near the top of the webpage on SQL: 

![](http://i.imgur.com/m1OdNoe.png)


6. Then you will see this:

![](http://i.imgur.com/DORUAW2.png)


7. Delete the (purple/orange) message and place this message.

For the Tables 

> _UltraPermissions_BungeePermissions._

> _UltraPermissions_Groups._

> _UltraPermissions_Permissions._

use this command **The First Command** in the file ([Command](http://www.mediafire.com/file/493wq775eumy9pl/UltraPermissions_Changing_Names_Commands.yml)) _(if you already Downloaded the file you don't have to do it again)_

For the Table 

> _UltraPermissions_Users_

use **The Second Command** in the file ([Command](http://www.mediafire.com/file/493wq775eumy9pl/UltraPermissions_Changing_Names_Commands.yml)) _(if you already Downloaded the file you don't have to do it again)_

8. Change `NEWNAME` to the new name you want to give your group and change `oldname` to the name is was before (the name right now)

9. For example, I had the old group `Admin` and want to change it to `SuperAdmin`.

![](http://i.imgur.com/45un78w.png)


10. Press Start and the group name is changed.

11. Do you have Multiple groupname changes look down here to do it as fast as possible.

![](http://i.imgur.com/06TqBQA.png)


12. When done Press Start and all Groupnames are changed at ones.

13. Go into **your server(s)**.

14. Go into the **UltraPermission Folder(s)**.

15. Go into the **System Folder(s)**.

16. Go into you **_Permissions.yml(s)_**.

**NOTE:** You need to do this on all your server that are connected to MySQL.

17. Change there also every `oldname` to there `NEWNAME`.

18. Save the file.

19. When all names are changed and everything is done You can start all your server again.

**NOTE:** When you change a name you need to write the name exactly the same in all other table.




