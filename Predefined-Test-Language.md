# Predefined Device Operate functions
## 1.	assert

        do assertion to the result of previous step to determine if the step passed or failed.
        e.g. if you expect the result of previous text check match, then write "assert true" following "check id/xx xxx"
        
## 2.	check

        check id existency(not visibility! sometimes a view does not show up, e.g. widgets in the other launcher page),
        if text is given, check if it is identical with what shows on the screen.

        format: check <id>[(child path id sequence)] [text]
        Note: DO NOT INCLUDE SPACE IN THE CHILD PATH

        e.g. check id/title_text Personalize Homescreen
        e.g. check id/parent(4,3,2,2) my text is text
        
## 3.	checkTextInclusion

        check if the given text is included in the message of the specified resource id. (2015-07-22)
        e.g. checkTextInclusion id/icon_descriptive_text icon to see your Zones.
        
## 4.	checkchild

        [obsoleted] 
        This method is merged with 'check'. Kept here for backward compatibility.
        This is an extension to method 'check' to handle child elements whose id is not unique within the layout.
        e.g.  checkChild id/parent (4,3,2,2) my text is text
        note:  the final text string is optinal. If not specified,  will check if the child exists
        
## 5.	click

        click by a view id(or parent id with child path), a point in (x, y) coordinates,
        or the text in a view (text box, button etc.).

        format: click <view_id>|<view_id>(child path id sequence)|text/<target text>|(x,y)
        e.g. click id/button
        e.g. click id/card_holder_id(2,0,0,0,0,1)
        e.g. click text/Show me
        e.g. click (100,200)

        
## 6.	clickchild

        [obsoleted] 
        This method is merged with 'click'. Kept here for backward compatibility.
        click a certain child for one unique ID
        use it while there are multiple same name ID, but there is one unique root parent

        format: clickchild <root node ID> <child branch id list>
        e.g. clickchild id/root (0,1)
        
## 7.	compare

        compare a snapshot file with an expected image file(by default in PNG format). this usually follows
        a takesnapshot step in a testcase.
        if the snapshot file is identical with the expected target file, return True.
        otherwise return False.

        (Note: UI checking depends on various external factors, for example, different screen brightness value would
        make the snapshots different, leading to unexpected compare results. therefore comparing snapshots is no longer
        recommended. If you insist on automated pixel-level UI testcases, make sure you have these factors well managed)

        format: compare <live captured snapshot> <target prepared snapshot>
        e.g. 'setup' is a predefined directory to hold prepared snapshots, you may define your own directories.
        takesnapshot app_drawer_icon_on_screen.png
        compare app_drawer_icon_on_screen.png setup/designed_app_drawer_icon.png
        
## 8.	comparex

        compare a snapshot file with a set of expected files
        if the snapshot file is identical with one of the files, return True.
        otherwise return False.
        
## 9.	drag

        tap and hold the screen from the start point to the end point, or from the center of the start view to the center of the end view

        format:
        drag (x0,y0) (x1,y1)
        drag id/start_view id/end_view

        e.g. drag (0,1) (100,100)
        
## 10.	interval

        set sleep interval between each action
        
## 11.	keypress

        press a key
        e.g. keypress KEYCODE_HOME

        check http://developer.android.com/reference/android/view/KeyEvent.html for the full list
        KEYCODE_DPAD_LEFT 21
        KEYCODE_DPAD_RIGHT 22
        KEYCODE_DPAD_UP 19
        KEYCODE_DPAD_DOWN 20
        KEYCODE_TAB 61
        KEYCODE_ENTER 66
        ...

        
## 12.	longpress

        long press a UI element by view id, a point or text
        format: 1. longpress <view id> [seconds]
                2. longpress <parent view id>(child path) [seconds]
                3. longpress text/<target text> [seconds]
                4. longpress (100,200) [seconds]

        
## 13.	sleep

        sleep for given seconds, can be float
        e.g. sleep 2.5
        
## 14.	start

        start an activity (openActivity() in C{Android} can do the same thing)
        e.g. start com.android.dial
        
## 15.	swipe

        swipe the screen in the given direction (left, right, up or down)
        e.g. swipe left
        
## 16.	takesnapshot

        take snapshot of the full screen and save it to the file with the given filename
        format: takesnapshot [filename]
        e.g. takesnapshot a1.png
        
## 17.	takesnapshotx

        take a snapshot of the given area and save it to the file with the given filename

        format: takesnapshotx (x1,y1) (x2,y2) [filename]
        e.g. takesnapshotx (0,0) (400,400) a2.png
        
## 18.	type

        type the given string in the screen
        e.g. type I'm OK
        

# Predefined Test functions (You may add more to your needs)
## 1.	changeDeviceTime

        change device time
        usage: changeDeviceTime <min>
        e.g. changeDeviceTime 60  # adjust to 60 minutes later
        
## 2.	dragDownStatusBar

        drag to show the Android Tray
        
## 3.	freshInstallApp

        remove and install app with the specified build number(optional).
        
## 4.	installApp

        sample implementation: install app with the specified build number(optional) on device
        
## 5.	makeNetworkBothConnected

        enable WiFi and mobile network connection
        
## 6.	makeNetworkBroken

        disable WiFi and mobile network connection
        
## 7.	makeNetworkDataConnected

        disable WiFi and enable mobile network connection
        
## 8.	makeNetworkWiFiConnected

        enable WiFi connection
        
## 9.	removeApp

        uninstall the App
        
## 10.	removeAppLog

        remove the App's log file
        
## 11.	removeNotification

        swipe to remove the first notification in Android Tray
        
## 12.	startApp

        launch the App
        
## 13.	stopApp

        force stop the App
        
## 14.	testAppLog

        search app log for specified key words
        
## 15.	testMonkeyTest

        run Monkey test for the given count times (default is 500)
        e.g. testMonkeyTest 5000
        
## 16.	upgradeApp

        sample implementation: replace app with new version
        