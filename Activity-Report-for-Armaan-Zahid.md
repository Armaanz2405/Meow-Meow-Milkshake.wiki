> ## CI103

> ### 05/27/24 - 06/02/24 Activity Report
>
> * Issues: There are no issues to report.

> **Interactable Shop Feature - Shop Button Code - ToDo**
>
> * Around 30 mins
> * I added in the code for the shop button in game.js, added the button itself in game.html, and coded the icon for the icon in game.css. This button makes the player be able to access the shop popup, which I coded in game.js. The popup overlays the cafe screen and also darkens the cafe screen, to keep focus on the shop screen.
> * 05/30/24 @ 8:06 am moved to Review

> **Interactable Shop Feature - Background Design - ToDo**
>
> * Around 30 mins
> * I drew the artwork for the repeating background that appears in the shop, uploading this background to the repository and coding it in through game.css. For the background, I wanted it to be a small square that is able to repeat, making it so that it fits to any screen size.
> * 05/28/24 @ 9:39 am moved to Review

> **Interactable Shop Feature - Nighttime Code - ToDo**
>
> * Around 40 mins
> * I coded the nighttime theme upgrade for the shop in game.js and added the styling for the background in game.css. This is a cheap upgrade that allows the user to unlock a night theme for the cafe, and I made it so that if they buy the upgrade it switches the CSS background for the cafe and ordering scenes. It is also a toggleable button in case the user wants to switch back to the day theme.
> * 05/27/24 @ 11:34 pm moved to Review

> **Interactable Shop Feature - Trash Can Code - ToDo**
>
> * Around 40 mins
> * Similar to the blender speed shop upgrade, I coded the trash can penalty decrease for the shop in game.js. This makes it so that the penalty for the shop is lessened, making it easier for the player if they mess up. I added a new variable for the trash can penalty, and made it so that the upgrade alters this variable if the player buys the upgrade.
> * 05/27/24 @ 8:59 pm moved to Review

> **Interactable Shop Feature - Blender Speed Code - ToDo**
>
> * Around 40 mins
> * I coded the shop upgrade for the blender speed in game.js. This makes it so that when the upgrade is bought in the shop, it alters the variable for the blender speed. I implemented a new variable for blender speed to add this adjustment, and replaced it for the timeout in the blender function.
> * 05/27/24 @ 7:49 pm moved to Review

Signed off by: Armaan Zahid , Christy Tran, Xin Zheng, Maggie Kocorowski 

> ### 05/20/24 - 05/26/24 Activity Report
>
> * Issues: There are no issues to report.

> **Interactable Shop Feature - Trash Can Icon - ToDo**
>
> * Around 30 mins
> * I drew the artwork for the trash can icon that would appear in the shop. This artwork will be used for the button to buy the upgrade where the player can reduce the penalty of using the trash can. 
> * 05/27/24 @ 11:46 am moved to Review

> **Interactable Shop Feature - Nighttime Icon - ToDo**
>
> * Around 30 mins
> * I began drawing the artwork for the moon icon which would be used in the shop. This piece of artwork is used to be able to buy the night theme for the cafe. We were originally going to do a day-night cycle, but it was repurposed to be used in the shop instead.
> * 05/20/24 @ 11:27 pm moved to Review

> **Interactable Shop Feature - Blender Speed Icon - ToDo**
>
> * Around 30 mins
> * The artwork for the blender speed icon was represented by a lightning symbol which I drew. This would be used to increase the speed at which the blender mixes the milkshakes, essentially allowing the user to make milkshakes faster.
> * 05/20/24 @ 10:50 pm moved to Review

> **Interactable Shop Feature - Shop Button Icon - ToDo**
>
> * Around 30 mins
> * I drew the shop button icon, which would be used to access the shop. It is represented by a paw which has the words "Shop" drawn inside of it. I wanted this icon to appear in the cafe scene, and it allows the player to access the shop popup.
> * 05/20/24 @ 9:49 pm moved to Review

Signed off by: Armaan Zahid, Christy Tran, Maggie Kocorowski, Xin Zheng

> ### 05/13/24 - 05/19/24 Activity Report
>
> * Issues: Worked on fixing several issues like the speech bubble popping up too early after a second customer walks in. Also fixed the new customer's order not being randomized and a display issue with the result image.

> **Interactable Kitchen Features - Blender Timer - ToDo**
>
> * Around 1 hr
> * I edited game.js to add a five-second timer to the blender in the kitchen. This makes it so that there is a period of time where the player has to wait when making the customer's order, instead of instantly being able to make the order. This also puts another variable in place that can also be affected by the upcoming shop user story features.
> * 05/19/24 @ 11:27 pm moved to Review

> **Interactable Kitchen Features - Button Sounds - ToDo**
>
> * Around 1 hr
> * Edited game.html and game.js to add the rest of the button sounds to all of the buttons in the kicthen. This adds a level of interactability to the kitchen and makes the user feel like they're actually putting the ingredients in the kitchen. I found the sounds online on royalty-free websites and uploaded them. Then, I added the code to make it play when the buttons are clicked.
> * 05/19/24 @ 9:24 pm moved to Review

Signed off by: Armaan Zahid, Xin Zheng, Christy Tran, Maggie Kocorowski

> ### 05/06/24 - 05/12/24 Activity Report
>
> * Issues: There are no issues to report.

> **Interactable Order Features - Reclick Order Button - ToDo**
>
> * Around 30 mins
> * I edited game.js to make sure that the chosen order does not change if the player reclicks on the customer's order button. This is made to keep the order consistent if the customer is still the same. This was done by making sure it isn't randomized if the order's variables are already filled up.
> * 05/12/24 @ 10:58 pm moved to Review

> **Interactable Order Features - Fix Order Image Placement - ToDo**
>
> * Around 1 hour
> * I had to edit game.js to fix the order image placement inside the order bubble on the ordering scene. This was done by using all of the id's for each individual topping choice for the sizing of the images, and then applying a centering style in game.css to center the picture inside of the order bubble.
> * 05/12/24 @ 9:27 pm moved to Review

> **Interactable Order Features - Implement Credits Code - ToDo**
>
> * Around 30 mins
> * I edited game.html and game.css to add the new credits image at the bottom right of the entire game screen. This was done by adding placement in game.css to make it appear at the bottom right, and also scaling down the size so that it isn't too big. Then, I added the code in game.html for it to appear.
> * 05/12/24 @ 8:16 pm moved to Review

> **Interactable Order Features - Implement Music Button Code - ToDo**
>
> * Around 30 mins
> * I edited game.html, game.css, and game.js to add the new music toggler button to the top right of the game screen. In game.css, I made it so that it is placed at the top right of the screen. Then, I made the button appear by adding it in game.html, and then making it toggle between the off and on image in game.js.
> * 05/12/24 @ 7:26 pm moved to Review

> **Interactable Order Features - Implement Cafe Button Code - ToDo**
>
> * Around 30 mins
> * I edited game.html and game.css to add the new cafe and kitchen buttons to the cafe and kitchen screens. This was done by adding placement code in game.css and then adding the button images in game.html so that they appear on their respective screens.
> * 05/12/24 @ 6:11 pm moved to Review

Signed off by: Armaan Zahid, Christy Tran, Xin Zheng, Maggie Kocorowski

> ### 04/29/24 - 05/05/24 Activity Report
>
> * Issues: There are no issues to report.

> **Interactable Machine Feature - Trash Can Button Functionality - ToDo**
>
> * Around 1 hour
> * Edited the game.js file and coded functionality to the trash can button. This button clears all chosen variables within the kitchen and also resets all images. As a result, the player has a clean slate in the kitchen if they mess up their chosen order.
> * 05/05/24 @ 9:14 pm moved to Review

> **Interactable Machine Feature - Implement Player Restrictions - ToDo**
>
> * Around 1 hour
> * Edited the game.js file and coded a specific order in the making of the milkshake inside of the kitchen scene. The player cannot click on a button outside of this order: Ice Cream > Milk > Blender > Whipped Cream > Syrup > Topping. This uses a lot of if statements and sends the player an alert so that they know what to pick first.
> * 05/03/24 @ 9:43 am moved to Review

> **Interactable Machine Feature - Mixer Button Code Functionality - ToDo**
>
> * Around 1 hour
> * Edited the game.js file and coded functionality to the mixer button in the kitchen scene. This mixer button displayed a full mixed milkshake based on what the player chose for the ice cream. As a result, it chooses the display path based on what was clicked before, hides the old ice cream and milk, and displays the new blended milkshake.
> * 05/03/24 @ 12:33 am moved to Review

Signed off by: Armaan Zahid, Xin Zheng, Maggie Kocorowski, Christy Tran

> ### 04/22/24 - 04/28/24 Activity Report
>
> * Issues: Had some issues with moving tasks so some of them have the wrong times.
> * The first hour of lab was dedicated to planning and preparing for the next sprint. The team created new tasks, and a new burndown chart, and prepared to complete a new user story.

> **Interactable Machine Feature - Milk 2: Oat Milk - Review**
>
> * Around 15 minutes
> * Verified that the oat milk carton was created for the kitchen screen. The art correctly fits the template of the kitchen background and displays correctly.
> * 04/28/24 @ 10:01 pm moved to Done

> **Interactable Machine Feature - Milk 3: Almond Milk - Review**
>
> * Around 15 minutes
> * Verified that the almond milk carton was created for the kitchen screen. The art correctly fits the template of the kitchen background and displays correctly.
> * 04/28/24 @ 9:41 pm moved to Done

> **Interactable Machine Feature - Topping 9: Chocolate Chips - Review**
>
> * Around 15 minutes
> * Verified that the container for the chocolate chip topping was created for the kitchen screen. The art correctly fits the template of the kitchen background and displays correctly.
> * 04/28/24 @ 9:20 pm moved to Done

> **Interactable Machine Feature - Ice Cream Flavor 8: Birthday Cake - Review**
>
> * Around 15 minutes
> * Verified that the container for the birthday cake ice cream flavor was created for the kitchen screen. The art correctly fits the template of the kitchen background and displays correctly.
> * 04/28/24 @ 9:12 pm moved to Done

Signed off by: Armaan Zahid, Christy Tran, Xin Zheng, Maggie Kocorowski

> ### 04/15/24 - 04/21/24 Activity Report
>
> * Issues: There are no major issues to report.
> * The first hour of lab was dedicated to preparing for our Sprint Review and actually performing the Sprint Review. The next half hour of lab was spent on the Sprint Retrospective with our team.

> **Interactable Machine Feature - Topping 4: Marshmallow Display - Review**
>
> * Around 10 minutes
> * Verified that the marshmallow topping art was created for display purposes on the milkshake. The art is small enough to fit on the milkshake and fits with the aesthetic of the game.
> * 04/21/24 @ 10:12 pm moved to Done

> **Interactable Machine Feature - Topping 7: Graham Crackers - Review**
>
> * Around 10 minutes
> * Verified that the graham cracker topping container was created for the kitchen screen. The art correctly fits the template of the kitchen background and displays correctly.
> * 04/21/24 @ 8:49 pm moved to Done

> **Interactable Machine Feature - Topping 3: Strawberry - Review**
>
> * Around 10 minutes
> * Verified that the topping container for the strawberries was created for the kitchen screen. The art correctly fits the template of the kitchen background and displays correctly.
> * 04/21/24 @ 8:28 pm moved to Done

> **Interactable Machine Feature - Topping 5: Blueberries - Review**
>
> * Around 10 minutes
> * Verified that the topping container for the blueberries was created for the kitchen screen. The art correctly fits the template of the kitchen background and displays correctly.
> * 04/21/24 @ 8:16 pm moved to Done

> **Interactable Machine Feature - Topping 6: Cherry - Review**
>
> * Around 10 minutes
> * Verified that the container for the cherries was created for the kitchen screen. The art correctly fits the template of the kitchen background and displays correctly.
> * 04/21/24 @ 8:05 pm moved to Done

Signed off by: Armaan Zahid, Maggie Kocorowski, Christy Tran, Xin Zheng

> ### 04/08/24 - 04/14/24 Activity Report
>
> * Issues: There are no major issues to report.

> **Interactable Machine Feature - Milk 1: Whole Milk - Review**
>
> * Around 10 minutes
> * I verified that the whole milk carton was successfully drawn and placed in the kitchen folder within our repository. The whole milk carton is distinguishable from the rest of the cartons and stands out to the player.
> * 04/14/24 @ 10:43 pm moved to Done

> **Interactable Machine Feature - Syrup 4: Caramel Display - ToDo**
>
> * Around 20 minutes
> * I designed the caramel syrup display on the milkshake using the same color as the caramel syrup bottle. This design is consistent between both designs.
> * 04/14/24 @ 4:07 pm moved to Review

> **Interactable Machine Feature - Syrup 3: Strawberry Display - ToDo**
>
> * Around 20 minutes
> * I designed how the strawberry syrup topping will look on the milkshake. The design resembles the same color/hex code as the syrup bottles for the strawberry syrup.
> * 04/14/24 @ 3:50 pm moved to Review

> **Interactable Machine Feature - Syrup 2: Peanut Butter Display - ToDo**
>
> * Around 20 minutes
> * I designed the peanut butter syrup display on the milkshake using the same color as the peanut butter syrup bottle. This design is consistent between both designs.
> * 04/11/24 @ 4:13 pm moved to Review

> **Interactable Machine Feature - Syrup 1: Chocolate Display - ToDo**
>
> * Around 20 minutes
> * I designed how the chocolate syrup topping will look on the milkshake. The design resembles the same color/hex code as the syrup bottles for the chocolate syrup.
> * 04/11/24 @ 3:00 pm moved to Review

> **Interactable Order Features - Create Ordering Scene - ToDo**
>
> * Around 30 minutes
> * I went into the code within game.html and created the ordering scene to be able to structure the content and layout of the page where the customer makes their order to the player. This scene will appear after the player presses the question mark above the customer that walks in.
> * 04/11/24 @ 1:53 pm moved to Review

Signed off by: Armaan Zahid, Xin Zheng, Christy Tran, Maggie Kocorowski

> ### 04/01/24 - 04/07/24 Activity Report
>
> * Issues: There are no major issues to report.
> * The majority of the time during lab was spent completing the lab assignments and aligning our team with our goal once again. We started to organize our next sprint, while also completing any discussions about future plans and also creating the burndown charts.

> **Interactable Machine Feature - Topping Sound Effects - ToDo**
>
> * Around 40 minutes
> * For this task, I looked around royalty-free sound effects websites for an appropriate sound effect for the toppings. This sound effect would play when the user places the topping on the milkshake. It took a while to find an appropriate sound effect for this one, because of the broad variety of toppings it needed to cover. I ended up going with a bag-shaking sound effect and continued to code the sound effect to play when any topping was added in the kitchen.
> * 04/07/24 @ 2:12 pm moved to Review

> **Interactable Machine Feature - Milk Sound Effects - ToDo**
>
> * Around 40 minutes
> * In this task, I found royalty-free sound effects again, but this time for the milk pouring into the milkshake cup. This is supposed to be a satisfying sound effect for the player, and hopefully lets the player know that milk is being poured into the milkshake cup. After finding an appropriate sound, I coded the sound effect to play when any milk was added in the kitchen.
> * 04/07/24 @ 2:57 pm moved to Review

> **Interactable Machine Feature - Design Kitchen Interface - ToDo**
>
> * Around 10 minutes
> * I verified that the kitchen interface was successfully created inside of the kitchen scene. The interface correctly displays containers and the mixer in preparation for the milkshake base and other buttons to be overlayed. The interface is also visually pleasing to the player.
> * 04/07/24 @ 8:18 pm moved to Review

Signed off by: Armaan Zahid, Xin Zheng, Maggie Kocorowski, Christy Tran

> ## CI102
>
> ### 03/04/24 - 03/10/24 Activity Report
>
> * Issues: There are no issues to report.
> * Most of the time this week was preparing for our sprint review and also recording our final presentation.

> **Interactable Store Feature - Customer Walking Animations - Review**
>
> * Around 10 minutes
> * I successfully verified that the randomized customer that spawned in would go through a walking animation from the door to the counter. This animation is smooth and goes through the sprite sheets successfully.
> * 03/10/24 @ 7:17 pm moved to Done

> **Interactable Store Feature - Generated Random Customer - Review**
>
> * Around 10 minutes
> * I went and tested the repository to see if this task was successfully completed. Through multiple tests, I could see that a randomized customer would spawn every time that I refreshed the page. This task was completed successfully.
> * 03/10/24 @ 7:33 pm moved to Done

> **Interactable Machine Feature - Syrup 4: Caramel - Review**
>
> * Around 10 minutes
> * For this piece of artwork, I successfully verified that an acceptable vision was created. The art correctly displayed a bottle of caramel syrup, with a logo on the label to indicate what it is for the player to use.
> * 03/10/24 @ 9:31 pm moved to Done

> **Interactable Machine Feature - Topping 1: Rainbow Sprinkles - Review**
>
> * Around 10 minutes
> * This task and all acceptance criteria were successfully completed. An aesthetically pleasing artwork of rainbow sprinkles was made, and there is art for sprinkles on top of the milkshake to go along with this piece of art.
> * 03/10/24 @ 9:44 pm moved to Done

> **Interactable Machine Feature - Topping 8: Biscoff Cookie - Review**
>
> * Around 10 minutes
> * This artwork of biscoff cookies was successfully completed and visually pleasing. It matches the style of the other artworks in the kitchen, and there is also corresponding artwork for the biscoff cookie on the milkshake to go along with this art.
> * 03/10/24 @ 9:56 pm moved to Done

Signed off by: Maggie Kocorowski, Christy Tran, Armaan Zahid, Xin Zheng

> ### 02/26/24 - 03/03/24 Activity Report
>
> * Issues: There are no issues to report.
> * Spent a lot of time this week learning how to use the program to draw art

> **Interactable Machine Feature - Syrup 1: Chocolate - ToDo**
>
> * Around 50 minutes
> * For this piece of art, I had to draw a chocolate syrup bottle. First, I picked an appropriate color for the syrup. Then, I began to draw a chocolate bar on the label so that the player is able to know that they are using chocolate syrup. The process of drawing took a while because I am not very experienced with art.
> * 03/02/24 @ 5:17 pm moved to To Review

> **Interactable Machine Feature - Syrup 2: Peanut Butter - ToDo**
>
> * Around 50 minutes
> * For this piece of art, I had to draw a syrup bottle for peanut butter syrup. I picked an orangish-brown color for the syrup, resembling peanut butter. Then, I drew an image of a peanut on the label of the syrup bottle. This took a while because I had to get the shape and curves right.
> * 03/02/24 @ 9:37 pm moved to To Review

> **Interactable Machine Feature - Syrup 3: Strawberry - ToDo**
>
> * Around 50 minutes
> * For this piece of art, I drew a strawberry syrup bottle. First, I picked a pinkish-red color for the color of the syrup. Afterward, I began to draw a strawberry on the label. I tried to find a good red color to fit the strawberry and added black dots for the seeds. I think that the finished product looks okay.
> * 03/02/24 @ 8:25 pm moved to To Review

Signed off by: Armaan Zahid, Xin Zheng, Maggie Kocorowski, Christy Tran

> ### 02/19/24 - 02/25/24 Activity Report
>
> * Issues: There are no issues to report.
> * Majority of the time in lab was spent on planning our sprint and creating new tasks to go with that sprint.

> **Interactable Store Feature - Create Player Character - ToDo**
>
> * Around 50 minutes
> * For this task, the chosen character from the selection page had to be transferred to the main cafe HTML page. After this was completed, the new character needed to be placed on the cafe scene using JavaScript and CSS styling. I worked on scaling the picture down to fit the size of the cafe screen and the register in front of the cat. After that, the chosen character is successfully displayed in front of the register.
> * 02/24/24 @ 12:30 am moved to To Review

> **Self Select Feature - Cat Character Design 1 - Review**
>
> * Around 10 minutes
> * I successfully verified that a cute cat character design was made and put onto our selection screen. The cat breed is unique and provides the user with options for their character selection.
> * 02/22/24 @ 11:11 am moved to Done

> **Self Select Feature - Cat Character Design 4 - Review**
>
> * Around 10 minutes
> * Another cute cat character was made for selection by the user. This cat is also a different breed, so there are different options for the user. I think that our options are unique
> * 02/22/24 @ 11:21 am moved to Done

Signed off by: Armaan Zahid, Christy Tran, Xin Zheng, Maggie Kocorowski

> ### 02/12/24- 02/18/24 Activity Report
>
> * Issues: There are no issues to report.

> **Self Select Feature – Selecting Cat Interface Design – ToDo**
>
> * Around 1 and a half hours
> * I worked on stylizing the features that Christy coded so that the selection screen would look aesthetically pleasing. First, I set the inner canvas background to a different color so that the pictures aren't on a blank screen. Then, I worked on spacing the features on the page correctly. The character images would appear in the center and the prompt for the name under it. Lastly, I added our signature font styling to the text on the page, and then it was finished.
> * 02/17/24 @ 5:04 pm moved to Review

> **Self Select Feature – Create Sound Effects – ToDo**
>
> * Around 40 minutes
> * We wanted to add sound effects for when the player selects one of our four characters, so I went online and searched for a meow sound effect to play when the player selects one of the characters. I went through a lot of them until I found one that fit really well. Then, I added the code so that the sound effect plays when one of the buttons is pressed.
> * 02/17/24 @ 6:57 pm moved to Review

> **Interactable Store Feature – Background Music – ToDo**
>
> * Around 35 minutes
> * I wanted to find something that works really well for the music in the cafe itself since the user will be listening to it for the majority of the game. After searching online, I settled on a jazzy song that would play in the cafe because it fits well in my opinion. The rest of the team liked it as well, so I added the track to the game.html file.
> * 02/17/24 @ 7:33 pm moved to Review

> **Loading Feature – Enter Button Functionality – Review**
>
> * Around 10 minutes
> * I successfully verified that the button to enter the game works correctly on the intro screen. It is also stylized very well and the art for the button looks really good!
> * 02/18/24 @ 10:45 pm moved to Done

Signed off by: Armaan Zahid, Christy Tran, Xin Zheng, Maggie Kocorowski

> ### 02/05/24- 02/11/24 Activity Report
>
> * Majority of this week's lab time was taken up by the fact that we had to set up VS Code to connect with our remote repository for everyone in the group. I had to download Git and learn how to commit and push changes to the remote repository.
> * Issues: There are no issues to report.

> **Loading Feature – Background Music – ToDo**
>
> * Around 40 minutes
> * I found a website that provided royalty-free music and shared it with the team for any future needs. After searching through various categories on the website, I found a calming and relaxing track that I think would fit the loading screen. After I downloaded it, I moved it into my local repository and then pushed the changes into the remote repository.
> * 02/08/24 @ 12:10 pm moved to Review

> **Code Base – Create CSS Files – ToDo**
>
> * Around 40 minutes
> * Most of the day was taken up by figuring out how to connect VS Code to our remote repository. After that, I learned how to create and code files within VS Code and how to push/commit changes to the remote repository. I created all of the corresponding CSS files we needed for our HTML pages and then pushed the changes into the remote repository.
> * 02/08/24 @ 12:50 pm moved to Review

> **Self Select Feature – Background Music – Review**
>
> * Around 10 minutes
> * I successfully verified that the correct track was in the background music folder, and it was named correctly for the cafe as well.
> * 02/11/24 @ 3:16 pm moved to Done

> **Code Base – Create HTML Files – Review**
>
> * Around 10 minutes
> * I successfully verified that all of the corresponding HTML files were created in the remote repository. Additionally, they all had the basic template for an HTML file included, which was a nice addition. This is a crucial step for the future of our game.
> * 02/11/24 @ 3:27 pm moved to Done

Signed off by: Armaan Zahid, Xin Zheng, Christy Tran, Maggie Kocorowski