Welcome to the ledmusic wiki!
The purpose of this project is to create a system that takes the frequency from music and display it on an LED strip. Themes are assigned to songs to change the color scheme for each song. This project consists of 2 parts, a music player developed in Python with PyQt and threading and a bread board and Arduino. 

The base bread board design and Arduino code was adopted from David Wang. Thank you David! His Instructable can be found at the following URL. http://www.instructables.com/id/Blinking-LEDs-to-the-Frequency-of-Musi/?ALLSTEPS. To the base bread board I added three more transistors so instead of 3 frequencies being filtered 6 will be. The Arduino code (named ledmusic.ino) was edited to shift values inputted to desired color targets that relate to whatever the theme is. The values were also re shifted to land in a larger range since most input values were around 230-255.  The theme colors would be sent from the python web player when songs were changed. The music player finds music files and folders containing music files in the Music Folder and then displays them in a Qt model. When songs are clicked they are added to a playlist that is traversed on song after another. Currently if the song does not have a theme yet, one will have to be added in the console. All song's themes are added to an SQLite database along with the rest of the metadata(lifted using mutagen). The database is used to save themes as well as provide querying functions to make a playlist of songs. 


Things that need to be finished/edited:
1. Finish guessing next theme algorithm
2. Give more music themes for guessing.
3. Add bpm algorithm
4. Clean Code
5. Add shuffle function