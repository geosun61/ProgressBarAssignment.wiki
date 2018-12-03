Welcome to the ProgressBarAssignment wiki!

# Introduction
ProgressBar is a component in Android Studio that lets you see the progress of a certain operation. There are two ways the ProgressBar works the first way is the indeterminate and the second is the determinate. Indeterminate is used when you do not know how long an operation will take and determinate is used when you know how long an operation takes. The progress bar is used for user interface to show the progress of an operation. 

# History
The ProgressBar was introduced in API 1 at the very beginning of Android Studio. ProgressBar belongs to the library android.widget.ProgressBar. 

# Major methods
Progress Bars can be used in XML or the Java code. For **XML** you would use this to create a progress bar:

`<ProgressBar 
android:id="@+id/progressBar" 
android:layout_width="wrap_content"   
android:layout_height="wrap_content"/>`

**In the Java code:**

`ProgressBar(Context context)`

These two can either be used to create a progress bar on the screen.
Other methods that are often used are:

**In java code:**

`getMax()`- returns the max value of the progress range, default value is 100

`getMin()`- returns the minimum value of the progress range, default value is 0

`setMax(int max)` – sets the maximum value the progress bar can reach

`setMin(int min)` – sets the minimum value for the progress bar where its starts at

`setProgress(int progress)` – sets the value of the progress for a value specified

`getProgress()` – gets the progress bars current status

**in XML:**

`android:indeterminate` – enables the progress bar to indeterminate mode takes only two values true or false

example: android:indeterminate  = “true” or “false”


`android:max` – sets the max value for the progress bar

example: `android:max = “25”`

then the max value would display 25 instead of the default value 100


`android:min` - sets the minimum value for the progress bar

example: `android:min = “22”`

then the minimum value would be 22 instead of the default value 0 


`android:progress` – sets the progress value between 0 and a max value

example: `android:progress = “65”`

then the progress displayed will be 0 – 65 instead of the default value 0 – 100
