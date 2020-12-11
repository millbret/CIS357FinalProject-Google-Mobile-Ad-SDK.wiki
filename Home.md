# **Google Mobile Ad SDK Tutorial**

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
Your Code inside your `Android Manifest.xml` file should look something like this now:
![Manifest File](https://ibb.co/S76QK7Y)