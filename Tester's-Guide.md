With AndJoin, any tester with basic python programming experience can write automated testcases without knowing how to control a Android device.

## Start customizing AndJoin for your App and run your first automated test
#### Configure config.ini
 * provide the values for each mandatory parameters following the guidance inline
   ```ini
   [APP]
   # the product's full name used in test report
   PRODUCT_NAME=apidemos

   # the short name of the product that may be used in build filename
   PRODUCT_SHORT_NAME=apis

   # the android package name, e.g. com.google.map
   APP_PKG_NAME=com.example.android.apis

   # the filename of the app log on device
   APPLOG_FILE=

   # the app's version prefix used to verify the installed apk file version. e.g. '3.0.' (OPTIONAL)
   APP_VERSION_PREFIX = 1.0.

   # the app's version used to locate the build apk file. e.g. '1.0.0_rel'
   APP_VERSION = 1.0
   ```
 * provide the values for the optional parameters

#### Setup build environment
 * setup local build file directories, build number file and build file in file system. Then set BUILD_FILENAME and LOCAL_BUILD_ROOT_PATH in AppTestRunner.py
   ```python
   BUILD_FILENAME = PRODUCT_NAME + '.apk'
   """ the filename of the apk file"""
   
   LOCAL_BUILD_ROOT_PATH = "/home/your_username/workspace/build/%s" % PRODUCT_NAME
   """ the path of local build root directory """
   ```
 * mount remote jenkins(or other CI tool) build delivery path to local directory and set BUILD_ROOT_PATH to that directory in AppTestRunner.py; Then set BUILDNUM_FILE_PATH and BUILD_FILE_PATH.
   ```python
   BUILD_ROOT_PATH = "/home/your_username/jenkins/%s" % PRODUCT_NAME
   """ the path of remote build root directory"""
   
   BUILDNUM_FILE_PATH = path.join(BUILD_ROOT_PATH, APP_VERSION, 'buildnum.txt')
   """ the path of the file containing build number """
   
   BUILD_FILE_PATH = path.join(BUILD_ROOT_PATH, APP_VERSION, BUILD_FILENAME)
   """ the path of the build file """
   ```
 * implement getCurrentBuildNumber() and getLatestBuildNumber() in AppTestRunner.py
   ```python
   def getCurrentBuildNumber(self):
       """ sample implement: get it from com.xxx.xxx_preferences.xml
       <int name="pref_current_app_version_code" value="604" />
       @return: build number (integer)
       """
   
   @staticmethod
   def getLatestBuildNumber():
       """
       sample implementation:
       @return: build number (integer)
       """
   ```
 * implement getBuild() in AppTester.py
   
   ```python
   def getBuild(self):
        """
        sample implementation:
        get build file from build server and place it in the directory specified in AppTestRunner.installApp()
        @return: result (boolean)
        """
   ```
#### Setup App log
 * implement scanExceptionInApplog() in AppTester.py
   
   ```python
   def scanExceptionInAppLog(self, file_path):
        """
        sample implementation: scan the app log for exceptions, parse the grep output to 2 dicts
        @param file_path: file path
        @return: two maps: one keeps formulated exceptions and the other keeps raw exceptions
        @rtype list
        """
   ```
 * configure APPLOG_FILE_PATH in AppTestRunner.py
   
   ```python
   APPLOG_FILE_PATH = '/data/data/%s/app_logs/%s' % (APP_PKG_NAME, APPLOG_FILE) if len(APPLOG_FILE.strip()) > 0 else ''
   """ log file path (sample) """
   ```
 * configure APP_LAUNCH_ACTIVITY in AppTestRunner.py
   
   ```python
   APP_LAUNCH_ACTIVITY = APP_PKG_NAME + '/.ApiDemos'
   """ the activity name to launch the App """
   ```
#### Customize test report (OPTIONAL)
 * implement generateTestReport() in AppTester.py, or just use the sample implementation provided.

## Write your testcases

Now you could start writing your testcases. But before you can do that, you need to be aware of how to locate the view you're going to test and how to get its view id.

#### Locate the view and get the id

There're 3 ways to find it:
 * use the test script "view_id_finder.py" provided in tools directory **(RECOMMENDED)**
```bash
~/workspace/AndJoin$ tools/view_id_finder.py
```
 * use "Hierarchy Viewer" which is shipped inside Android SDK
to start it, run:
```bash
~/workspace/AndJoin$ monitor &
```
 * use "uiautomator" which is also part of Android SDK
to start it, run:
```bash
~/workspace/AndJoin$ uiautomator &
```

#### Write your testcases and Organize them in test suites
 * testcase files have suffix '.tc'. I already provided a sample testcase named "example.tc" under "tc" directory. You may copy that and rename it to whatever.tc as you wish.
 * change the section values. e.g. the line before @TITLE specifies the test title and @DESC specifies the description. (NOTE: DO NOT append your title next to @TITLE, just make sure you start on a new line.)
 * provide the test steps under @SETUP, @VALIDATION and @TEARDOWN respectively.
  * Don't know what test steps are available? Try this under your work directory:
  ```bash
  ~/workspace/AndJoin$ ./helper.py
  ```
  it will list all the available test commands with format and examples.
 * Create test suite file
  * suite files have suffix '.ts'. Again, I already provided a sample test suite file named "example.ts" under "ts" directory. You may copy that and rename it to whatever.ts you wish.
  * To add new testcases, start a new line, add the testcase filename(without suffix) and a descriptive message with colon in the middle. One line for one testcase - that's the rule ;)

check below for a sample testcase and a test suite:

![case and suite](http://oo6n0ltcv.bkt.clouddn.com/AndJoin_suite_and_case.png)

#### Configure the DEFAULT_TEST_SUITE in AppTestRunner.py
Now you should be able to run your first test! try:
```bash
~/workspace/AndJoin$ ./AppTester.py your_suite_name
```
#### Debug your testcases
you may use the testcase_debugger.py in tools directory to debug your new testcase immediately without adding it to a test suite as below.

```bash
~/workspace/AndJoin$ ./tools/testcase_debugger.py -f tc/example.tc
```
this test script will generate detailed log to help you find any issue with your testcase.

## Add your own test methods (Advanced)
You may combine some of the basic device control methods into a single method so that you can simplify your testcases by adding only one line to do all the steps included. here's how to make it:
1. define your method name
2. append "do_" to your defined name as the method name and add it as a member of class AppTestRunner in AppTestRunner.py
3. call the required methods as your testcase requires one by one
4. verify your new method


Good Luck!