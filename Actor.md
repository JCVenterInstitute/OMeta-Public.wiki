You need to have 'General-Admin' role to see Admin menu. New actors need to have 'General-View' role to see public project data.

> Helpful Links: (How to setup first Admin user?)[Installation#create-database]

# Add a new actor
You need to have 'ActorAdmin' role to add new actor. 
1. Go to **Admin** > **User Management**
2. Click **Add New Actor**
3. Fill required(*) inputs. User ID is the LDAP username.
4. Click **Register**
			
# Edit an existing actor
PS. You cannot edit user id.
1. Go to **Admin** > **User Management**
2. Click **Edit Actor** next to the actor you want to edit.
3. Make necessary changes.
4. Click **Update**
			
# Add a new actor role to Ometa
1. Go to **Admin** > **User Management**
2. Click **Add Actor Role**
3. Select role type(Access Group or Edit Group) and type new actor role. 
4. Click **Add**
			
# Delete an existing actor
Ometa currently doesn't allow to delete any existing actor. You can remove 'General-View' role to limit their access.