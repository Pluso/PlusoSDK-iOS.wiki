Welcome to the PlusoSDK-iOS wiki!


## Installation
Add PlusoSDK.framework into **Embedded binaries** of your target.

![Add to embedded binaries](https://github.com/Pluso/PlusoSDK-iOS/blob/master/images/screen1.png)

You have to initialize PlusoSDK with your API key in AppDelegate

Objective-C

``` Objective-C
#import <PlusoSDK/PlusoSDK.h>

...

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    [PlusoSDK setAPIKey:YOUR_API_KEY];
    return YES;
}
```

Swift

``` Swift
import PlusoSDK

...

func application(application: UIApplication, didFinishLaunchingWithOptions launchOptions: [NSObject: AnyObject]?) -> Bool {
    PlusoSDK.setAPIKey(YOUR_API_KEY)
    return true
}
```
## Usage
Now you can create your own Pluso Action Bar:

###Automatic

Objective-C
``` Objective-C
#import "UIViewController+PLSDKActionBar.h"

- (void)viewDidLoad {
    [super viewDidLoad];
    [self addActionBarOfType:PLSDKActivityTypeShare shareURLString:@"https://itunes.apple.com/ru/app/luuk-zakazi-manikur-ukladku/id931968289?l=en&mt=8"];
}
```

Swift
``` Swift
import PlusoSDK

override func viewDidLoad() {
    super.viewDidLoad()    
    [self .addActionBarOfType(PLSDKActivityType.Share, shareURLString:"https://itunes.apple.com/ru/app/luuk-zakazi-manikur-ukladku/id931968289?l=en&mt=8")]
}

```

###Manually

In Interface Builder

![Set class of view in storyboard or xib](https://github.com/Pluso/PlusoSDK-iOS/blob/master/images/screen2.png)

or in code:

Objective-C

``` Objective-C
PLSDKActionBar *actionBar = [[PLSDKActionBar alloc] initWithFrame:CGRectMake(0, 519, 320, 49)];
actionBar.type = PLSDKActivityTypeRate;
actionBar.feedbackEmail = @"support@youremail.com";
actionBar.shareURLString = @"https://itunes.apple.com/ru/app/luuk-zakazi-manikur-ukladku/id931968289?l=en&mt=8";
actionBar.delegate = self;
[view addSubview:actionBar];
```

Swift

``` Swift
let actionBar: PLSDKActionBar = PLSDKActionBar.init(frame:CGRectMake(0, 519, 320, 49))
actionBar.type = PLSDKActivityType.Rate
actionBar.feedbackEmail = "support@youremail.com"
actionBar.shareURLString = "https://itunes.apple.com/ru/app/luuk-zakazi-manikur-ukladku/id931968289?l=en&mt=8"
actionBar.delegate = self
view.addSubview(actionBar)
```

You should implement delegate method

Objective-C

``` Objective-C
#pragma mark PLSDKActionBar delegate

- (void)PLSDKActionBarShouldBeClosed:(PLSDKActionBar *)actionBar {
    //Here you have to hide the actionBar, update constraints or frames
}
```

Swift

``` Swift
func PLSDKActionBarShouldBeClosed(actionBar: PLSDKActionBar!) {
    //Here you have to hide the actionBar, update constraints or frames
}
```

##Sharer

You can use Sharer to share NSURL without any UI provided by PlusoSDK.

Objective-C
``` Objective-C
#import <PlusoSDK/PLSDKSharer.h>

@implementation ViewController

- (IBAction)shareViaFacebook:(id)sender {
    [PLSDKSharer shareUrl:[NSURL URLWithString:@"https://itunes.apple.com/ru/app/luuk-zakazi-manikur-ukladku/id931968289?l=en&mt=8"] withProvider:PLSDKShareProviderFacebook delegate:self];
}

@end
```

Swift
``` Swift
class ViewController: UIViewController, PLSDKActionBarDelegate, MFMessageComposeViewControllerDelegate {

    @IBAction func shareViaFacebook(sender: AnyObject) {
        let URL : NSURL = NSURL(string: "https://itunes.apple.com/ru/app/luuk-zakazi-manikur-ukladku/id931968289?l=en&mt=8")!
        PLSDKSharer.shareUrl(URL, withProvider: PLSDKShareProvider.SMS, delegate: self)
    }

    func messageComposeViewController(controller: MFMessageComposeViewController!, didFinishWithResult result: MessageComposeResult) {
        controller.dismissViewControllerAnimated(true, completion: nil)
    }
}
```

## Customization

You can customize your action bar both in IB and code.

In IB use the following attributes:

![Set class of view in storyboard or xib](https://github.com/Pluso/PlusoSDK-iOS/blob/master/images/screen3.png)

In code:

Objective-C

``` Objective-C
actionBar.barColor = [UIColor whiteColor];
actionBar.buttonsColor = [UIColor blackColor];
```

Swift

``` Swift
actionBar.barColor = UIColor.blackColor()
actionBar.buttonsColor = UIColor.whiteColor()
```

![Set class of view in storyboard or xib](https://github.com/Pluso/PlusoSDK-iOS/blob/master/images/screen4.png)