This is a description and walkthrough for the XDI Ninja! browser plugin that is like "Twitter for data".

## Scenario

You install a plugin in your browser. You can add you own "cloud addresses" as well as other people's cloud addresses. Cloud addresses point to Cloud Cards, which in turn contain attributes such as first name, last name, etc. This assumes that you and/or other people have already created Cloud Cards using the [Cloud Manager](https://cloud-manager.xdi2.org/).

## Walkthrough

**Step 1:** You start by clicking on the XDI Ninja! button in the browser toolbar. This opens a popup window. Continue by typing one of you own "cloud addresses". For example, this could be **=markus#home** for a "Home" Cloud Card, or **=markus** for a default Cloud Card.

[![](http://projectdanube.github.io/xdi-ninja/shot_ninja_1.png)](http://projectdanube.github.io/xdi-ninja/shot_ninja_1.png)

An XDI discovery step will be performed to find your XDI Cloud. You will also be asked to authenticate with a secret token (password).

***

**Step 2:** Now your Cloud Card should be added and visible in the popup window. All public attributes of the Cloud Card are displayed and periodically refreshed.

[![](http://projectdanube.github.io/xdi-ninja/shot_ninja_2.png)](http://projectdanube.github.io/xdi-ninja/shot_ninja_2.png)

***will 

**Step 3:** Next to your own Cloud Card, you may click a "Preferences" button. This is an easy way to log in to your [Cloud Manager](https://cloud-manager.xdi2.org/), where you can create and manage your Cloud Cards.

[![](http://projectdanube.github.io/xdi-ninja/shot_ninja_3.png)](http://projectdanube.github.io/xdi-ninja/shot_ninja_3.png)

***

**Step 4:** In the right half of the popup window, you may add other people's Cloud Cards.

[![](http://projectdanube.github.io/xdi-ninja/shot_ninja_4.png)](http://projectdanube.github.io/xdi-ninja/shot_ninja_4.png)

Adding other people's Cloud Cards uses the XDI public link contract and therefore does not require authentication.

***

**Step 5:** Just like your own Cloud Cards on the left half, other people's Cloud Cards on the right half are also periodically refreshed.

[![](http://projectdanube.github.io/xdi-ninja/shot_ninja_5.png)](http://projectdanube.github.io/xdi-ninja/shot_ninja_5.png)

***

**Step 6:** Assuming the user approves, the XDI connection request is sent to their XDI Cloud, where a new XDI link contract is instantiated, based on the XDI link contract template.

[![](http://projectdanube.github.io/xdi-ninja/shot_ninja_6.png)](http://projectdanube.github.io/xdi-ninja/shot_ninja_6.png)

A confirmation page is displayed. The confirmation page has a "Return to +acmenews Website" button, which contains an XDI connection result. The purpose of the XDI connection result is to return to the RA's website the address of the new link contract instance. The user's XDI cloud number is also part of the XDI connection result.

The user clicks the "Return to +acmenews Website" button.

The XDI connection result embedded in the "Return to +acmenews Website" button:

	/$is$ref/([=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24)
	[+]!:uuid:0b0a38c7-1120-4194-ad4c-2f52acc0e1a5#login{$do}/#/([=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24/[+]!:uuid:0b0a38c7-1120-4194-ad4c-2f52acc0e1a5)[+]!:uuid:0b0a38c7-1120-4194-ad4c-2f52acc0e1a5#login$do

***

**Step 7:** After clicking the "Return to +acmenews Website" button, the XDI connection result is submitted to the RA's website.

[![](http://projectdanube.github.io/xdi-ninja/shot_ninja_7.png)](http://projectdanube.github.io/xdi-ninja/shot_ninja_7.png)

The RA's website examines and validates the XDI connection result. It contains the address of the new XDI link contract. It also contains the user's XDI cloud number, which the RA can use to establish a login session.

A confirmation page is displayed. This constitutes the end of the XDI Connect flow.

***

**Step 8:** This is an "internal view" of the RA's website. It lists the most recent successful XDI Connect flows, and the users' cloud numbers.

[![](http://projectdanube.github.io/xdi-ninja/shot_ninja_8.png)](http://projectdanube.github.io/xdi-ninja/shot_ninja_8.png)

***

**Step 9:** After completing the XDI Connect flow, the AA may log in to their [Cloud Manager](https://cloud-manager.xdi2.org/) and view the XDI link contract that has been instantiated.

[![](http://projectdanube.github.io/xdi-ninja/shot_ninja_9.png)](http://projectdanube.github.io/xdi-ninja/shot_ninja_9.png)
