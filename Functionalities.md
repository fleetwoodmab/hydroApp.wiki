![image](https://user-images.githubusercontent.com/73135677/165551450-3b4d0734-6bca-4aac-9851-3db855ada89d.png)


# adding
![image](https://user-images.githubusercontent.com/73135677/165551310-f8fdd2b0-7acf-49cf-8584-344b8c7b360e.png)

the addDrink() function takes 4 values: the size of the glass (= amount) you've drank, the type of liquid, and time and date of intake. To confirm the state of the new entry, there is an isAdded value and if/else method that alerts the user of its state.

Example on how to fill it:
![image](https://user-images.githubusercontent.com/73135677/165552669-33552960-e5c4-4b59-8400-46420b6a497b.png)



# listing
![image](https://user-images.githubusercontent.com/73135677/165551532-8e91b5a5-40bc-4f3b-be9b-5f0927ddf8e9.png)
![image](https://user-images.githubusercontent.com/73135677/165551571-ef5e460d-efd2-4e65-acb6-5bd12a6ad955.png)
![image](https://user-images.githubusercontent.com/73135677/165551587-d35bc2da-6e69-4c18-a3e0-24c6ad101ce4.png)

A couple of listing methods exist: list all entries, list entries per date or per liquid

# goal
![image](https://user-images.githubusercontent.com/73135677/165551749-0ffaf29b-d556-482e-b63d-74b432e6af92.png)
You can check if you've achived the 1200mL goal on a certain date. It works just like listPerDate() and adds all the sizeGlassMl values together to see if they're >= 1200

# updating
![image](https://user-images.githubusercontent.com/73135677/165551651-8a3a7d10-6c5d-4928-90f1-7c84fbdf6c80.png)

the updateDrink() function list all the existing drink entries. It takes 4 values: the size of the glass (= amount) you've drank, the type of liquid, and time and date of intake. You need to retype of all the values and can modify more than one values at a time.
To confirm the state of the new entry, there is an if/else method that alerts the user of its state.

# deleting
![image](https://user-images.githubusercontent.com/73135677/165552593-5808e899-7d78-4371-ad59-0cab219d6f0e.png)

deleteDrink() list all the existing entries. to delete an entry, choose the entry index you wish to delete. an if/else method informs you of the state of deletion.

# saving and loading 
![image](https://user-images.githubusercontent.com/73135677/165551678-2f809205-d0fd-486c-b5fe-2b3e8ad3f95a.png)
saving and loading works through XML through JSON. it's the first thing you'll do and the last thing you'll do when opening up the app.
