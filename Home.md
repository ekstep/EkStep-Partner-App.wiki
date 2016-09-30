# Generic Partner Application

Generic Partner App is distribution of data between Ekstep(Genie) and it's partner(Akshara,Aser etc).

Generic Partner App will launch from Genie App and get back to Genie after completion of all process.

Generic Partner App will register one time after successful registration. It could be start session and send partner data to Genie Services.

In Generic Partner App, there is  one configuration file(config.json) where Partner can define their name and own set of rules like number of fields with description with their data types.


<h5>The minimum requirements for Android Studio are:</h5>
<b>Windows</b><br>
1. Microsoft Windows  10/8/7/Vista/2003 (32 or 64-bit)<br>
2.Java Development Kit (JDK) 7<br>

<b>Mac OS X</b><br>
1. Mac  OS X 10.8.5 or higher, up to 10.9 (Mavericks)<br>
2. Java Runtime Environment (JRE) 6<br>
      Java Development Kit (JDK) 7<br>

<b>Linux</b><br>
1. GNOME or KDE desktop<br>
2. Oracle Java Development Kit (JDK) 7<br>

<b>Software required</b><br>
1.Android studio<br>
   http://developer.android.com/sdk/index.html<br>


2. JDK<br>
   http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html<br>


<b>Installation</b><br>
1.Install  JDK<br>
2.Set Path of JDK in Windows follow below links<br>
   http://www.javatpoint.com/how-to-set-path-in-java<br>

  After setting path restart system.<br>
3.Install Android studio<br>
   After successful installation open Android studio.<br>



<b>Source Code</b><br>
1.Download the source code<br>
  https://github.com/ekstep/Generic-Scripts-PUBLIC<br>
			  
2. Unzip(extract) it<br>
	
   After successful this, You have source-code of Generic partner app.<br>


<b>Import Source Code into Android Studio</b><br>
1.Open Android Studio<br>

2.Select File option(from Top left corner) then select Open.. Option<br>
Then select path of source code( e.g. C:\Generic-Scripts-PUBLIC-master)<br>

3.Left SIDE-BAR there is option project click on Project<br>
 You will see Generic-Scripts-PUBLIC-master(Project-name)<br>

4.Click on Generic-Scripts-PUBLIC-master ->app->src->main->assets->config.json<br>


5.Open Config.json file<br>
  Change in this file according to your requirements.<br>


</b>
<b>6 . To Change Logo of App</b><br>
 a).  Go inside particular folder<br>
      C:\Generic-Scripts-PUBLIC-master\app\src\main\res<br>
 b). Copy icon inside<br>
     drawable-hdpi<br>
     drawable-mdpi<br>
     drawable-xhdpi<br>
     drawable-xxhdpi<br>
     drawable-xxhdpi<br>

   With respective dimensions name as partner_logo each image(there is already partner_logo just overwrite it)<br>
<b>7.  Change App Name<b><br>
  1. Open String.xml file, You will find this file<br>
     Generic-Partner-App\app\src\main\res\values<br>
  2. Inside String.xml file<br>
     you will find "<string name="app_name">GPA</string> "<br>
     change GPA by Partner-Name 


8.Run option on Top toolbars<br>
  Click Run->Run app<br>
  After  successful running it will build apk at following locations<br>

C:\Generic-Scripts-PUBLIC-master\app\build\outputs\apk<br>
Generic-Partner-App-1.0.local-debug.apk<br>

Now you can install this apk .<br>
Enjoy :)<br>

			 
   

<b>Here example of Config.json file</b>

```javascript
{
  "partnerName": "LME",
  "partnerId": "org.ekstep.partner.lme",
  "partnerPublicKey": "MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAvgDm/lRk4ZU4ZUAaLRqXhzxGbRzSFOjOsIEgGAMYkh3+pULK/9evvOhI5X2afbnLLTo6h9MzjzWKio/G5jTH8YRS61ohBnhL8TKkVwXlU9GYnvOZimIoizPXimhNrVcAYvo4GNwrB9sxGFyNPup0CBCnyWifdhKOWGo5LGhNCP9ehmJJchPw23RN+VeF/fsW9WVJNTZFXy4WYbsM7YVGcQWYgCZX4eNqBcckP3aXaFTej1pPHfti2n+BLmudGK60lnZ4ePBidEi6WoPzpMrdMnwzkYOnQ8KBV0LKJr0vzqATzxGMC85fo1OUm+ZMobdl8SCLAzn5+2WFnNKyct1mtwIDAQAB",
  "sections": [
    //------------------Section represented by[ ] --------------------
    [
      {
        "SectionHeading": "Employee Details",  //Section 1st heading it will display on Top
        "instructions": {
          "title": "Star(*) denotes Mandatory field.",  //if Any instruction you want to give inside partucular section  as title
          "displayOrder": 2  // displayOrder representing position of  field ,it will show  at 2nd position inside partucular section
        }
      },
      {
        "fieldName": "Email-Id",   //It's fieldName which will display as Label
        "fieldvalue": {
          "fieldType": "Text",
          "fieldInputType": "textEmailAddress", //where user will enter email  e.g. dhruvraj123@gmail.com
          "validation": {
            "flag": false,  //false represents don't validate field
            "minimum": 8,   // It represents mimimum '8' character should  be
            "maximum": 12   // It represents maximum '12' character should  be
          }
        },
        "fieldHint": "enter aplhabet character",  //fieldHint as Help what fieldInputType should be
        "displayOrder": 1,  //displayOrder representing position of  field, it will show  at 1st position inside first section
        "fieldValues": []
      },
      {
        "fieldName": "FirstName", //It's fieldName which will display as Label
        "fieldvalue": {
          "fieldType": "Text",
          "fieldInputType": "text",//where user will enter FirstName  e.g. Dhruv
          "validation": {
            "flag": true,  //true represents  validate field
            "minimum": 3,  // It represents mimimum '3' character should  be
            "maximum": 25  // It represents maximum '25' character should  be
          }
        },
        "fieldHint": "enter aplhabet character",
        "displayOrder": 13,
        "fieldValues": []
      },
      {
        "fieldName": "Skills", //It's fieldName which will display as Label
        "fieldvalue": {
          "fieldType": "MultipleChoiceMore", //MultipleChoiceMore means You can select one or more options
          "fieldInputType": "None", //fieldInputType None means where user has to select from given option
          "validation": {
            "flag": true,  //true represents  validate field
            "minimum": 1,  // It represents mimimum '1' field has to select
            "maximum": 2   // It represents maximum  '2' field has to select
          }
        },
        "fieldHint": "You can select one or more options",
        "displayOrder": 5,
        "fieldValues": ["Java","PHP","Android","SAP"] // It showing the option list corresponding to field
      },
      {
        "fieldName": "Gender", //It's fieldName which will display as Label
        "fieldvalue": {
          "fieldType": "MultipleChoiceSingle", //MultipleChoiceSingle means You can select only one option
          "fieldInputType": "None",
          "validation": {
            "flag": true, //true represents  validate field
            "minimum": 1, // It represents mimimum '1' field has to select
            "maximum": 1  // It represents maximum '1' field has to select
          }
        },
        "fieldHint": "You can select one option only",
        "displayOrder": 6,
        "fieldValues": ["Male","Female"]
      },
      {
        "fieldName": "Password", //It's fieldName which will display as Label
        "fieldvalue": {
          "fieldType": "Text",
          "fieldInputType": "textPassword", //textPassword means it will hide what user is enetered e.g. ********
          "validation": {
            "flag": true, //true represents  validate field
            "minimum": 6,  // It represents mimimum '6' character should be
            "maximum": 10  // It represents maximum '10' character should be
          }
        },
        "fieldHint": "enter password max 10 char",
        "displayOrder": 4,
        "fieldValues": []
      },
      {
        "fieldName": "Joining Date", //It's fieldName which will display as Label
        "fieldvalue": {
          "fieldType": "Text",
          "fieldInputType": "date", //User has to select date from calander
          "validation": {
            "flag": true, //true represents  validate field
            "minimum": 1, // It represents mimimum '1' year should be from current date
            "maximum": 2 // It represents maximum '2' year should be from current date
          }
        },
        "fieldHint": "select date from calander",
        "displayOrder": 3,
        "fieldValues": []
      }
    ],
    //----------------------end of Section First-------------------------------------------
    //---------------------- Section Second-------------------------------------------

    [
      {
        "SectionHeading": "Address Details", //Section 2nd heading it will display below Section First
        "instructions": {
          "title": "",   //if Any instruction you want to give inside partucular section  as title, Here no instruction
          "displayOrder": 0 // displayOrder '0' means no title
        }
      },
      {
        "fieldName": "State", //It's fieldName which will display as Label
        "fieldvalue": {
          "fieldType": "DropDown", //DropDown means You can select only one option
          "fieldInputType": "None",
          "validation": {
            "flag": true, //true represents  validate field
            "minimum": 1, // It represents mimimum '1' has to select
            "maximum": 1 // It represents maximum '1'  has to select
          }
        },
        "fieldHint": "please select one state",
        "displayOrder": 1,
        "fieldValues": [
          "Karnataka",
          "Tamilandu",
          "Bihar"
        ]
      },
      {
        "fieldName": "Street Address", //It's fieldName which will display as Label
        "fieldvalue": {
          "fieldType": "TextComment",
          "fieldInputType": "textMultiLine", //textMultiLine means User can enter input more than one line
          "validation": {
            "flag": true, //true represents  validate field
            "minimum": 1, // It represents mimimum '1' line should be
            "maximum": 3  // It represents maximum '3' line should be
          }
        },
        "fieldHint": "enter address",
        "displayOrder": 2,
        "fieldValues": []
      }
    ],
    //----------------------end of Section Second----------------

    //------------------------Section third----------------------------
    [
      {
        "SectionHeading": "",// No heading
        "instructions": {
          "title": "",   //No title
          "displayOrder": 0 //No displaying position
        }
      },
      {
        "fieldName": "Age", //It's fieldName which will display as Label
        "fieldvalue": {
          "fieldType": "Text",
          "fieldInputType": "number", //where user can enter age as integer like 12,24,35,36 etc
          "validation": {
            "flag": true, //true represents  validate field
            "minimum": 3, // It represents mimimum value should be 3
            "maximum": 10 // It represents maximum value should be 10
          }
        },
        "fieldHint": "enter age in years only",
        "displayOrder": 1,
        "fieldValues": []
      },


      {
        "fieldName": "Mobile Number", //It's fieldName which will display as Label
        "fieldvalue": {
          "fieldType": "Text",
          "fieldInputType": "phone", //fieldInputType 'phone' means it will be integer like e.g. 8050691172
          "validation": {
            "flag": true, //true represents validate field
            "minimum": 10, // It represents mimimum '10' number should  be
            "maximum": 12  // It represents maximum '12' number should  be
          }
        },
        "fieldHint": "enter mobile number",
        "displayOrder": 2,
        "fieldValues": []
      },
      {
        "fieldName": "Price",
        "fieldvalue": {
          "fieldType": "Text",
          "fieldInputType": "numberDecimal", //where user can enter decimal values e.g. 50.65,75,85.82,
          "validation": {
            "flag": true,
            "minimum": 50,
            "maximum": 124
          }
        },
        "fieldHint": "enter Price ",
        "displayOrder": 10,
        "fieldValues": []
      }
    ]
  ]
}
```
<h2>Summary of Config.json</h2>

  Any partner can change only following things<br>
       i)PartnerName<br>
	ii)PartnerId<br>
	iii)PartnerPublicKey<br>
	iv)Sections<br>
	1.SectionHeading<br>
	2.instructions <br>
	   a)title
	   b)Displayorder
	3. fieldName<br>
	    a)validation<br>
		-flag :true/false<br>
		 minimum : integer value<br>
		 maximum :integer value<br>
	4. fieldHint<br>
	5. fieldValues<br>
	

<b>Generic Partner App functionaliy( for partner developer)</b><br>
 1. Register the partner(partner.register(String partnerID, String publicKey, IResponseHandler responseHandler))<br>
 2. Read the configuration file(readConfigFile())<br>
 3. Store the configuration file( storeConfigModel())<br>
 4. To start OE_EVENT (generateOEStartEvent() )<br>
 5. To display form (displayForm()) based on configuration file.<br>
 6. To validate form data( isValidateData())<br>
 7. Send data to Genie services( sendDataToGenieServices())<br>
    i.  End the partner session<br>
        partner.terminatePartnerSession(Util.partnerId, endSessionResponseHandler)<br>
	ii. Create Profile<br>
        userProfile.createUserProfile(profile, userProfileResponseHandler)<br>
        where you will get UID on succuess<br>

    iv. Set current User<br>
        userProfile.setCurrentUser(UID, currentuserSetResponseHandler)<br>

    v. Get current User<br>
       userProfile.getCurrentUser(currentGetuserResponseHandler);<br>

    vi. Start session<br>
        partner.startPartnerSession(Util.partnerId,startSessionResponseHandler);<br>

    vii. Send partner data to Genie services<br>
         partner.sendData(UID,partnerData,partnerDataResponseHandler);<br>
	viii. To end OE_EVENT (generateOEEndEvent() )<br>
	
 8. To exit the app(exitApp())<br>

	

# AKSHARA APP
Akshara App launches from **Genie** where welcome screen is Splash screen,
In splash screen automatically registration process happens. 
Registration process is only one time.

Akshara contains pre-loaded data of children information in local db(Sqlite).
Where user can  search child by name  using district,block cluster and school .
After finding child , it associate with existing child.


**Step Involved to map Child**

1. End the partner session 

    partner.terminatePartnerSession(Util.partnerId, endSessionResponseHandler)

2. Create Profile

   userProfile.createUserProfile(profile, userProfileResponseHandler)

   where you will get UID on succuess

3. Set current User

   userProfile.setCurrentUser(UID, currentuserSetResponseHandler)

4. Get current User

   userProfile.getCurrentUser(currentGetuserResponseHandler);

5. Start session

    partner.startPartnerSession(Util.partnerId,startSessionResponseHandler);

6. Send partner data to Genie services

   partner.sendData(UID,partnerData,partnerDataResponseHandler);


After this, Akshara will return back to Genie.