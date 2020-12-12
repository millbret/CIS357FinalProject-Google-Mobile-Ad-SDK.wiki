## **Overview**
I took the time to learn about the Google Mobile Ad SDK and how to implement ads into apps. In this tutorial I will show you how to implement a banner ad into the calculator app that we finished for HW 9 of CIS 357.
![Example of App Running](https://i.imgur.com/vrt0fjU.png)

## **Getting Started**


In this tutorial we will be using Android Studio as our IDE of choice. You will also need to have the final code for your conversion calculator app from HW9. If you did not complete that HW assignment or want to make sure that yours is as close to mine as possible I have included a branch in the repository titled: Base-Code that you can access by [clicking this link](https://github.com/millbret/CIS357FinalProject/tree/base-code) or going into the repository and changing branches.
Most of this tutorial will follow along how the google developer page shows how to do it however there will be some differences in how code is implemented due to how we implemented our conversion calculator app. All code that is needed in the tutorial will be provided as they come up in the step-by-step.

## **Step-By-Step Instructions**

### **Importing and Initializing the SDK**

The first thing we will need to do is make sure that `google()` is referenced. This step should be done already and if you enter your `build.gradle` file at the project-level you should see something like this inside of it:
```    
allprojects {
    repositories {
        google()
        jcenter()
    }
}    
```
Next we need to open the app-level `build.gradle` and add in this implementation under the dependencies `implementation 'com.google.android.gms:play-services-ads:19.6.0'` Afterwards don't forget to perform a Gradle Sync for the project. Android Studio should pop up with the option at the top of the window that has your gradle code.

Next we need to go to our `Android Manifest.xml` file. In this file we need to add a new meta-data tag as follows:

```
 <meta-data
            android:name="com.google.android.gms.ads.APPLICATION_ID"
            android:value="ca-app-pub-3940256099942544~3347511713"/>
```
The `android:value` used here can be replaced with your own admob app ID if you have one. The one used in this tutorial is a sample one given by Google to allow testing of ads inside apps rather than use real ads.

Next we need to initialize the SDK. Normally you would do this inside of our Main Activity however we just want to put our ads on just the calculator screen so instead we will enter our `MainFragment` and inside our `onCreateView()` function we want to paste this code: `MobileAds.initialize(getContext()){}`

### **Working with the Banner Ad**

Next we have to make our ad show up on inside the app. First thing we need to do is open up our `fragment_main.xml` file and enter the code display for the file and enter this set of code: 
```
<com.google.android.gms.ads.AdView
      xmlns:ads="http://schemas.android.com/apk/res-auto"
      android:id="@+id/adView"
      android:layout_width="wrap_content"
      android:layout_height="wrap_content"
      android:layout_centerHorizontal="true"
      android:layout_alignParentBottom="true"
      ads:adSize="BANNER"
      ads:adUnitId="ca-app-pub-3940256099942544/6300978111">
  </com.google.android.gms.ads.AdView>
```
After that you will see that the IDE does not like our ad view because we have not added any constraints to it. To fix that we will enter the design display for `fragment_main.xml` and drag the box that says "ads by Google" down away from the rest of our buttons and labels. We then will drag the two horizontal contraints to the edges of our screen for our app and then drag the bottom constraint down to the bottom of the screen and how our ad will be centered at the bottom of the app. You can play around with the size if you would like. After clicking on the ad you can enter in new values for AdSize as seen in the table provided by Google [here](https://developers.google.com/admob/android/banner#kotlin_3). In this tutorial we will stick with the AdSize constant `BANNER`.

We will now go back to our `MainFragment` file and add in this set of code inside the class at the top: `lateinit var mAdView:AdView` This it should look something like this now: 
```
class MainFragment : Fragment() {

    lateinit var viewModel: CalculatorDataViewModel
    lateinit var mAdView : AdView

    ... // rest of code
}
```

Lastly we will enter our ` onViewCreated()` section of our code and just paste in this set of code 
```
        mAdView = requireView().findViewById(R.id.adView)
        val adRequest = AdRequest.Builder().build()
        mAdView.loadAd(adRequest)
```

After that we are all done with working on the ad.

### **Enabling Multidex**

We are going to run into a problem with our code. Our app and its libraries will exceed the maximum allowed methods inside of its Dalvik Executable (DEX) file. This is a problem for our app because of the version we are running it on. Our app runs on a version prior to Android 5.0 so it does not natively have access to multidexing which is used to get around this limit so we will need to implement it ourselves.

The first thing we need to do is implement multidexing into our app-level 'build.gradle' file. Take this code and insert it inside our dependencies same as we did for the ad SDK: `implementation 'com.android.support:multidex:1.0.3'` We also need to include this line of text inside the `defaultConfig` of the app gradle `multiDexEnabled true`. We will again need to perform a Gradle Sync.

After that we will need to enter our `ConversionApp` code and change our class from `class ConversionApp : Application()` to `class ConversionApp : MultiDexApplication()` this should prompt you to import the appropriate library into the class to allow this to work. That should be all you need to fix this issue and now the code should run no problem.

## **Conclusion**

As you can see it is not too much work to implement a simple banner ad into our conversion calculator app. It is also possible to implement ads with Firebase. This would allow the app maker to see some more more metrics related to their users and who click on the ads and this can give further information if you use Google Analytics.

### Alternative Implementation of a Banner Ad

If you wanted to include the ad on every page of our app an alternative way of how to do it is as follows:
Iniitialize the SDK inside our `NavigationActivity` file inside the `onCreate()` function when doing it here however edit the initialization so it looks like this instead: `MobileAds.initialize(this) {}`. Insert all the code we used inside our `fragment_main.xml` instead into our `activity_navigation.xml` file editing the constraints however you like. Finally insert `lateinit var mAdView : AdView` inside the `NavigationActivity` and the following code beneath the initialization of the SDK and you should see the ad on every screen for the app, though depending on how you have the constraints it may block part of the app.
```
        mAdView = findViewById(R.id.adView)
        val adRequest = AdRequest.Builder().build()
        mAdView.loadAd(adRequest)
```

### Interstitial Ad Implementation

In addition to this implementation of the banner ad I also took some time to implement an Interstitial Ad that can be found either through this [link](https://github.com/millbret/CIS357FinalProject/tree/Interstitial) or in the branch of the repository called "Interstitial". In this version of the ad I have it set so that every other time the user clicks on the calculate button it will load an ad.

The steps leading up to the Interstitial Ad specific parts are the same as the banner except we will not initialize the SDK inside of `MainFragment`. So follow the original tutorial with the exception of the last paragraph in the **Importing and Initializing the SDK** and the **Working with the Banner Ad** section. This includes following the **Enabling Multidex** as that is required for this tutorial too.

After you have caught up with that go to the `MainFragment` file and add in `private lateinit var mInterstitialAd: InterstitialAd` inside the `MainFragment` class so it looks something like this:

```
class MainFragment : Fragment() {

    lateinit var viewModel: CalculatorDataViewModel
    private lateinit var mInterstitialAd: InterstitialAd
... //rest of the code
```

After that we will need to go inside the `onCreatView()` function and add these lines of code to create the ad object and to load the ad:

```
mInterstitialAd = InterstitialAd(getContext())
        mInterstitialAd.adUnitId = "ca-app-pub-3940256099942544/1033173712"
        mInterstitialAd.loadAd(AdRequest.Builder().build())
```

The resulting code should look something like this:

```
override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View? {
        mInterstitialAd = InterstitialAd(getContext())
        mInterstitialAd.adUnitId = "ca-app-pub-3940256099942544/1033173712"
        mInterstitialAd.loadAd(AdRequest.Builder().build())
        setHasOptionsMenu(true)
        return inflater.inflate(R.layout.fragment_main, container, false);
    }
```

Lastly we want to make the ad appear when the user clicks on the calculate button it will pop up. We will make it so that the user only sees the ad every other time they click on the calculate button using this code inside our calculate button listener. It should look like this with the bolded section being what we added to it:

```
button_calc.setOnClickListener {
            **if (mInterstitialAd.isLoaded) {**
                **mInterstitialAd.show()**
            **} else {**
                **mInterstitialAd.loadAd(AdRequest.Builder().build())**
            **}**
            doConversion()
        }
```

When you are done with that your final app should behave something like this:

![Interstitial Ad Gif](https://i.imgur.com/5Nd6MuB.gif)

### Helpful Links
If you would like to learn more about the Google Ads SDK you can click these links below:

[SDK Tutorial](https://developers.google.com/admob/android/quick-start#kotlin)

[Banner Ad Tutorial](https://developers.google.com/admob/android/banner#kotlin_3)

[Interstitial Ads (Pop up Ads)](https://developers.google.com/admob/android/interstitial)

[Native Ads](https://developers.google.com/admob/android/native/start)

[Rewarded Ads](https://developers.google.com/admob/android/rewarded-video)