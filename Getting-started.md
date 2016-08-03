# Getting started in iOS

This is a basic guide how to get started with CARTO Mobile SDK under iOS. It is made for a common use case: you have some map-based data what you want to visualize on mobile map, and possibly in web also. Then you may want to add some  interactions with your map view.

Steps in short:

1. Upload your data to carto.com, create a map visualization (optional)
2. Create minimal mobile app
3. Create a license key for your app in carto.com keys management
4. Add CARTO Mobile SDK to your app as dependency
4. Add CARTO MapView to your app
5. Configure map using viz.json of your CARTO visualization (optional)
6. Add additional data: pins, user location etc to the map
7. Download base map offline

## 1. Upload your data to CARTO
* Open http://carto.com, create new account there, or sign in with existing one
* If you want to show your existing data, then import your map data to carto.com Editor/Builder. See guides about about this in [CARTO Docs page](https://carto.com/docs/carto-editor/workflow/)
* Then create new Map. You can use various thematic maps, or just set colors and other styles for your map. See how the map works on web. In fact you can use exactly same map image in web and mobile.
* Finally click Share map, and in this page you will get a URL ending with viz.json, same what is used in Carto.js also.

## 2. Create mobile app
* Use Xcode to create new app Project. Just use any app type you like, Single View Application would be fine. 

## 3. Create license key for your app
* For your own app or new app take a note of the **Bundle Identifier** of your app - this was given in previous step. You define it in the app project when you add app, usually something something in com._yourcompany.yourapp_ format
* Open carto.com and go to **Settings** (your avatar icon) > **Your API Keys**. You should find **Mobile Apps** tab, where you can add new apps.
* Add new app, select _iOS_ as type and provide your app id from your project. This will generate you License Key what you need for your code


## 4. Add CARTO Mobile SDK to your app project.

 1. Get SDK package latest dev build: [sdk4-ios-snapshot-latest.zip](https://nutifront.s3.amazonaws.com/sdk_snapshots/sdk4-ios-snapshot-latest.zip)
 2. Unzip it and copy *CartoMobileSDK.framework* to the Xcode project root folder. Be sure to link the binary with your library (Build Phases > Link Binary with Libraries)
 3. The following binaries need to be linked as well: GLKit.framework, libz.tbd
 4. Add **nutibright-v3.zip** to your project as well. It is located in the same .zip file you just downloaded and extracted

## 5. Add MapView to your app.

*Extend ViewController and add MapView manipulation code into it. Make
sure it is Objective C++, not plain Objective C class*

1.  **Rename** ‘ViewController.m’ (comes with template) to
    ‘ViewController.mm’ to avoid compilation issues
2.  Make **ViewController.h** to extend **GLKViewController** instead of
    UIViewController
3.  Replace **YOUR\_LICENSE\_KEY** with your license key in code below.
    For this you need to register your app in your Carto web account, under **API keys** section.
    
``` {.brush: .objc}
#import <UIKit/UIKit.h>
#import <CartoMobileSDK/CartoMobileSDK.h>

@interface ViewController : GLKViewController


@end
```

and implementation **ViewController.mm** :

``` {.brush: .objc}
#import "ViewController.h"

@implementation ViewController

- (void)loadView {
  // The initial step: register your license. 
  // This must be done before using MapView
  [NTMapView registerLicense:@"YOUR_LICENSE_KEY"];
  [super loadView];
}


- (void)viewDidLoad {
    
    [super viewDidLoad];
    // minimal map definition code
    
    // The storyboard has NTMapView connected as a view
    NTMapView* mapView = (NTMapView*) self.view;
    
    // Create online vector tile layer, use style asset embedded in the project
    NTBinaryData* styleData = [NTAssetUtils loadAsset:@"nutibright-v3.zip"];
    NTAssetPackage* assetPackage = [[NTZippedAssetPackage alloc] initWithZipData:styleData];
    NTVectorTileLayer* vectorTileLayer = [[NTCartoOnlineVectorTileLayer alloc] initWithSource: @"nutiteq.osm" styleAssetPackage:assetPackage];
    
    // Add vector tile layer
    [[mapView getLayers] add:vectorTileLayer];
}

@end
```

5. Modify storyboard to enable Map View

*Default storyboard template uses UIView class, we need NTMapView here
instead.*

1.  Repeat next step with both **Main\_iPhone.storyboard** (and
    **Main\_iPad.storyboard** files, if you have both)
2.  Open Main.Storyboard, find *View Controller Scene -&gt; View
    Controller* and *View*. From Navigator window find **Identity
    Inspector**, and change the first parameter (Custom Class) to
    **NTMapView** (from the default UIView).

![storyboard sample](https://developer.nutiteq.com/images/xcode_storyboard.png)

## Additional materials

Mobile SDK API Reference for iOs: see _docObjC_ folder inside SDK .zip folder for HTML docs. Currently you need to browse this manually separately.

We have sample apps for all major mobile platforms:

* Android: https://github.com/CartoDB/mobile-android-samples 
* iOS: https://github.com/CartoDB/mobile-ios-samples 
* .NET for Xamarin (Android, iOS) and Windows Phone 10: https://github.com/CartoDB/mobile-dotnet-samples 

