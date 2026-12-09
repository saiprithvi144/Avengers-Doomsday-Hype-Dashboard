# Avengers Doomsday Hype Dashboard: Dynamic Tableau Dashboard

## Introduction

With the arrival of the new film from Marvel, Avengers: Doomsday, The objective was to build an interactive and fun dashboard that provides the user with all the relevant information required about the films and shows set in the MCU in order to enjoy the Doomsday movie to the fullest and follow along the overall MCU lore. The dashboard was built to showcase the unique challenges involved whilst creating this and how they were tackled with using the various features of Tableau to achieve the final output.

## Data Source

The data source was prepared using csv files from various sources on the internet. The files contain data about the following:

* titles
* actors
* characters
* release dates
* critic score
* fan score
* tickets sold
* Box office collections
* Phases
* Saga
* Format (Movie/Show/Special)
* Lore and Events
* Average Ticket Price
### Sources
* https://www.the-numbers.com/movies/franchise/Marvel-Cinematic-Universe
* https://boxofficewatch.com/franchises/marvel-cinematic-universe
* https://en.wikipedia.org/wiki/List_of_Marvel_Cinematic_Universe_films
* https://timeline-universe.fandom.com/wiki/Worldwide_Box_Office_(MCU)
* https://www.imdb.com/list/ls505369170/?sort=list_order%2Casc

### Data Source Preview

<img width="1675" height="499" alt="image" src="https://github.com/user-attachments/assets/25de4159-ed29-49b8-a483-02b885cfc4f3" />

## Building the title card and KPIs:

### Title card

Created a dummy variable to center the poster image which was added to the shapes repository on Tableau and the image with the Avengers Doomsday poster was selected.

### KPIs

A similar design philosophy was followed for the story, tickets, Gross revenue and Average critic score KPIs but selected MCU icons for the shapes this time. The KPI was added as a text label to the shape and a calculated field was used to display the result of each KPI along with the description of the resulting number.

### Doomsday Card

A fully functional day countdown was created in a calculated field using the TODAY() and DATEDIFF() functions and added flavor text alongside it.

### Lore Card

A parameter was created in order for the user to dynamically select a title and get all the relevant information pertaining to it. A calculated field was created for each measure or dimension that was required to be displayed on the lore card which were all connected to the same parameter.

### Lore Library

An extension called SuperTables was utilized to create a visually appealing table with a live search option inbuilt and in depth design options. The parameter is connected to the table to activate whenever a title was double clicked within the table.

### Animation

Four different dummy variables were created with the same value along with a unique icon (shape) to layer them on top of each other by merging the axes of each one called Measure Names. Then a feature called pages was utilized to create an illusion where the icons appear in order with a slow animation added in animation settings.

### Score vs Revenue Graph

The titles were set in columns sorted by their release date and the fan (audience) score & worldwide gross in millions were set in the rows. Then dual axis was used to merge them (But NOT synchronized) to show a line graph trend over time to see if there were movies with low rating that had a high gross revenue and vice-versa. Then an animation was added with pages and the lines were converted to circles. History was enabled in page settings to show the marks and trails during the page animations creating the illusion of an animated line graph.

### Buttons

Parameters and actions were used in sync to create buttons which were actually just worksheets with text in them. Two actions were assigned to each button, One to update the parameter and another one to navigate to the lore dashboard page.

## Main Dashboard

Title Card has a horizontal container wrapped around it with the text object alongside it to the left. The container was set to a black background and padding and spacing was used to create the pop-out effect.
KPIs were all placed in a horizontal container and made equidistant with the same design philosophy followed to create the pop-out effect.
Doomsday card has a horizontal container with the animation sheet to the left with animation control options and flavor text. The buttons were added inside separate containers in an intricate layout to create the arrangement of the buttons.
Fan score vs revenue graph just had the title changed and legends and animation controls were placed in the right side within a horizontal container.
Explore the archives is a navigation object used to go to the lore dashboard page.

### Main Dashboard page preview

<img width="1331" height="951" alt="image" src="https://github.com/user-attachments/assets/e7788dd1-7120-4769-87c5-f4ca5cfa6358" />

## Lore Dashboard

Lore Library was placed in a horizontal container and a title and caption were added to the top and bottom respectively. The caption instructs the user on how to select each movie in order to display its information below.
The Lore Card was placed in a horizontal container that dynamically changes if the buttons were used or a selection was made within the lore library table. A floating container was placed in the bottom right to show the avengers logo which is an image object placed within the container.
Return to HQ is a navigation object used to return to the main dashboard page.
Added a minimum and maximum resolution range for both dashboards to make it responsive and also prevent it from incorrect alignments.

### Lore Dashboard page preview

<img width="1333" height="948" alt="image" src="https://github.com/user-attachments/assets/fa8d8947-6d52-41a2-aebf-8756dcfa598e" />

##Key Insights

* There are a total of 62 movies/shows in the whole MCU with 3 Billion Tickets sold and over 35 Billion USD in revenue. The average critic score was 82.1% across all movies and shows.
* The Key movies and shows to be watched before the Doomsday movie are Endgame, Fantastic Four, Multiverse of Madness, Loki and Wakanda Forever.
* The graph shows the movies mostly stay consistent with high rating meaning high revenue and vice versa except for a few movies such as Age of Ultron, Black Panther, Shang Chi and a few more.
* The iconic moments for the movies and shows required for Doomsday were displayed in the lore card.
  

## Skills Demonstrated

* The completion of this project required a blend of technical proficiency and creative thinking:

* Data Visualization & Storytelling: Crafting intuitive interfaces that guide a user from high-level KPIs to granular, actionable insights.

* Tableau Proficiency: Application of Calculated Fields, Parameters, Animations and interactive filtering.

* UX/UI Design for Analytics: Using color theory and container-based layouts to improve data legibility and user engagement (KPIs, Animation).

* Requirement Fulfillment: Translating vague user needs into insightful information and stories (Parameter driven Lore Cards).

* Creative Thinking: Blending creativity with appeal and logical thinking to display clear insights (Fan Score vs Revenue Graph).

## Conclusion

This dashboard was created in order to help users who are fans of the Marvel Universe to catch up on the Lore, Timeline, Understand the Film performance (Revenue, Tickets), How others perceived those films (Critic/Fan Score) and guide them on how to equip themselves with all the necessary information (Lore dashboard) to enjoy the Doomsday film to the fullest. This project helped showcase the unique approach, technical expertise and creative prowess needed to successfully build it.
