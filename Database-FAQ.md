# Database FAQ
*  Where is the database located?
> opm\site.db
* How to create a new database?
> 1. Delete site.db
> 2. Open cmd in the OpenPasswordManager folder
> > `python`<br/>
> > `from opm.__init__ import db`<br/>
> > `db.create_all()`<br/>
> > `exit()`<br/>
