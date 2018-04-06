## Automated Testing
https://github.com/blavin/HappyDance/blob/master/Happy%20Dance/tests/UnitTest1.cs

openFileTest() - is used to test the Dance File created from tracking the avatar is correct. Checks if arbitrary thumb and spine positions are as should be. Also tests if the frame rate matches expected frames.

https://github.com/blavin/HappyDance/blob/master/Happy%20Dance/tests/CSVManager.cs

MassTestCSV() - is used to test all possible combinations of slider and dropdown and runs 500+ export commands. run through a test scene:(https://github.com/blavin/HappyDance/blob/master/Happy%20Dance/tests/test-Export-Menu.unity).


## Manual Testing 
With the difficulties of unity, automated testing can be a bit tricky. So we ran four tests comparing the text file of the dance and the actual video stream of the dance for four dance moves. With a little bit of delay the text file shadows the video stream, showcasing the function printOutput() and GetVector3FromFile() are working. 

![Dance1](https://github.com/blavin/HappyDance/blob/master/Documents/img/Dance1.PNG)
![Dance2](https://github.com/blavin/HappyDance/blob/master/Documents/img/Dance2.png)
![Dance3](https://github.com/blavin/HappyDance/blob/master/Documents/img/Dance3.PNG)
![Dance4](https://github.com/blavin/HappyDance/blob/master/Documents/img/Dance4.PNG)


For CSV Testing, our buttons are locked so we are testing the button ports the info to a CSV. 
![Dance2](https://github.com/blavin/HappyDance/blob/master/Documents/img/CSVImport.PNG)
![Dance3](https://github.com/blavin/HappyDance/blob/master/Documents/img/CSVExport.PNG)

Giving the correct final output that our sliders/drop downs showed.

![Dance4](https://github.com/blavin/HappyDance/blob/master/Documents/img/ExcelExample.PNG)


# Avatar Dance Move Testing:
We ran each of the dance moves individually to make sure they worked inside our scene before combining them. (Note, the frame rate is very low due to computer running program and OBS software.)


Dance Move one -
[https://github.com/blavin/HappyDance/blob/master/Documents/2018-04-05%2019-25-34.mp4](https://github.com/blavin/HappyDance/blob/master/Documents/2018-04-05%2019-25-34.mp4)


Dance Move two -
[https://github.com/blavin/HappyDance/blob/master/Documents/2018-04-05%2019-26-57.mp4](https://github.com/blavin/HappyDance/blob/master/Documents/2018-04-05%2019-26-57.mp4)


Dance Move three -
[https://github.com/blavin/HappyDance/blob/master/Documents/2018-04-05%2019-27-59.mp4](https://github.com/blavin/HappyDance/blob/master/Documents/2018-04-05%2019-27-59.mp4)


Dance Move four -[https://github.com/blavin/HappyDance/blob/master/Documents/2018-04-05%2019-29-07.mp4](https://github.com/blavin/HappyDance/blob/master/Documents/2018-04-05%2019-29-07.mp4)

