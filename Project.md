# Setup a Project
This will allow users to setup a project and define project attributes need to be tracked. For setting up project, user needs a project name, a parent project if there is, set the project secure or not, and public or not.

## Web Interface
You can setup a project from scratch or clone metadata from existing project into new one. You cannot edit the project name once it is created.
### Create a Project from scratch
1. Go to **Admin** > **Project Management**
2. Click **Project Setup**
3. Fill the form. General-Edit and General-View are the suggested group options.
4. Click **Create Project**
				
### Create a Project & Clone metadata from existing project
1. Go to **Admin** > **Project Registration**
2. Select Project Name that you want to clone metadata
3. Select Event Name ProjectRegistration 
4. Set your new Project Name and fill the necessary information required by existing project. 
5. Click **Submit to OMETA**
				
# Edit a Project
You can edit general project settings including public&secure&groups. You cannot edit the project name once it is created.
1. Go to **Admin** > **Project Management**
2. Click **Edit Project** next to the project you want to edit.
3. Make necessary changes.
4. Click **Update Project**

# Setup Project Attributes
> Helpful link: [How to add a new attribute](Helpful-Information#how-to-add-a-new-attribute)

Project attributes allow users to define all project attributes that users would like to track at project level. 
1. Go to **Admin** > **Metadata Setup**
2. Select the new project from drop-down list. 
2. Click **Add Event Meta Attribute** and select **ProjectUpdate** event type.
> Event type **ProjectUpdate** should exist if you created the database through installation steps. Otherwise, you can add a new event type **ProjectUpdate** through [How to add a new event type](#)
3. Select an attribute and check **Active** and **Project Metadata** boxes.
4. Click **Setup Event**
> Helpful Link: [Event Meta Attributes column definitions](Helpful-Information#event-meta-attributes-column-definitions)

> You can add multiple attributes after the first event setup.

# Setup Sample Events
**SampleRegistration** and **SampleUpdate** events will allow users to configure and customize sample level attributes. All the attributes that users would like to track at sample level should be checked as a sample metadata.

1. Go to **Admin** > **Metadata Setup**
2. Select the project from drop-down list. 
2. Click **Add Event Meta Attribute** and select **SampleRegistration** event type.
> Event types **SampleRegistration** and **SampleUpdate** should exist if you created the database through installation steps. Otherwise, you can add new event types  **SampleRegistration** and **SampleUpdate** through [How to add a new event type](#)
3. Select an attribute and check **Active** and **Sample Metadata** boxes. Check **Sample Required** box if the attribute is prerequisite for the sample.
4. Click **Setup Event**
5. Repeat steps for **SampleUpdate**
> Helpful Link: [Event Meta Attributes column definitions](Helpful-Information#event-meta-attributes-column-definitions)

> You can add multiple attributes after the first event setup.
			
# Delete an existing project
Ometa currently doesn't allow to delete any existing project. You can remove 'General-View' and 'General-Edit' roles to limit their access. 