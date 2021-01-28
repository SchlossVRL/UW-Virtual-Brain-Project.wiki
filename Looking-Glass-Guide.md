**Virtual Brain Looking Glass Guide**

To run the Virtual Brain on the Looking Glass, you will need a Looking Glass display, Leap Motion sensor, and a computer with a touchscreen display. The setup should be similar to what is pictured below. For this setup, a 4K monitor was used.

![Looking Glass display and touchscreen display](https://github.com/SchlossVRL/UW-Virtual-Brain-Project/blob/master/Images/LookingGlass/lkg_and_monitor.jpg)

The Looking Glass is the big glass box on the right. It displays a 3D image without the need to wear special glasses. The 3D brain environment will be displayed on the Looking Glass.

![Looking Glass display and Leap Motion sensor](https://github.com/SchlossVRL/UW-Virtual-Brain-Project/blob/master/Images/LookingGlass/lkg.jpg)

The small device sitting in front of the Looking Glass is called a Leap Motion. It tracks the user’s hands when they are placed about 6 inches above the device. This is how the participants will interact with the 3D testing environment. There is no need to touch the Looking Glass screen.

The Leap Motion should be able to see hands anywhere within the black taped area. It can also sense beyond this area, if additional space is required. The hand tracking can be jittery at first, but once it has seen a hand for a few seconds, it should stabilize.

**Starting the Test**

Simply run **VirtualBrain.exe** from the build folder to start the program.

![Subject number screen](https://github.com/SchlossVRL/UW-Virtual-Brain-Project/blob/master/Images/LookingGlass/subject_code.png)

The first screen will ask you to enter the subject number. Touch the white box and type in the number on the keyboard. Touch **Done** when you are ready for the test to start.

The test will begin with a tutorial. This teaches the participant how to interact with the 3D environment in the Looking Glass. The menu screen is mostly the same throughout all parts of the test. Participants should use their **right hand** to interact with the Looking Glass and their **left hand** to use the touchscreen menu.

![Touchscreen menu](https://github.com/SchlossVRL/UW-Virtual-Brain-Project/blob/master/Images/LookingGlass/menu.jpg)

The menu contains the following sections:
- **Left Area**:
- - This section displays a screenshot of the participant’s progress throughout the test. This is so they can refer to the answers they gave for previous sections.
- - At the top, there is reminder text that shows the current lesson, pre or post test, and subject number.
- - Below this text is a reminder for the participant, informing them how the red/blue/purple colors should be used for this portion of the test.
- **Top Right Area**:
- - At the top, the name of the current question is displayed.
- - Below, the current task is described. This tells the participant what they are expected to do for this question. On the right, there may be text with more detail on what is expected for this task.
- **Bottom Right Area**:
- - This is the tools menu. Almost every item here is a button that can be pressed.
- - The movement menu is on the left. Each of the arrow buttons will rotate the Looking Glass’ view of the brain in that direction. In the center, there is a **Reset View** button that returns the view to the where it was when the question began. Most questions can be answered correctly without having to rotate the view, but rotating makes things easier.
- - On the right there will be one of several menus: **Color**, **Label**, **Fiber**, or **Paint**. Each of these menus contains buttons with various items. Touching one of those buttons will select that item and allow it to be used in the 3D environment. This is visible as a small floating version of that item in front of the right index finger.
- - On the bottom, there are various buttons used to further interact with the 3D environment.
- - - The **Apply** button will apply the currently selected item to whichever part of the brain the participant is touching in the Looking Glass.
- - - The **Undo** button will undo the last applied action.
- - - The **Cancel** button is only visible when a fiber is being placed. This will cancel the current fiber in progress.
- - - The **Reset Paint** button is visible when painting. This will reset the painted object back to an all-white, unpainted version
- - - The **Back** button appears in the lower left. Pressing this will let the participant redo the previous question. Note: this will remove all answers given for the current question as well as the previous question (they must be re-answered)
- - - The **Done** button in the lower right should be pressed by the participant when they are done answering the current question. This will then load the next question, or if the last question has been finished, it will end the current test.

After each test, there may be a questionnaire. Participants simply need to touch their answers on the screen. The last questionnaire contains a text box. Participants should touch this text box, then type their answers on the keyboard.

![Continue screen](https://github.com/SchlossVRL/UW-Virtual-Brain-Project/blob/master/Images/LookingGlass/continue.png)

After each test is over, a screen will show up telling the participants to say they are done. Leave the program on this screen until it is time to start the next test. The experimenter should press the Continue button when ready.

When all tests have finished, the final screen will display. Simply press Escape to quit the program.
