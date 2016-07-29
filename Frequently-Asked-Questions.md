Q: What browsers are supported?
  - A: Most major browsers that support HTML5 should work with Pip.WebUI. We are testing the framework with IE11+, Edge, Chrome, Firebox, Safari. In Chrome it works "almost ideally", Firefox is the most closest to Chrome, Safari has some issues with animations and handling clicks (or not handling them), IE and Edge are extremely slow. But the issues we see are not that critical. We trace most of them to underlying implementation of Angular Material controls. Hopefully, new releases of that wonderful library will fix those issues

Q: What devices are supported?
  - A: The framework will run on any device that has compatible web browser. Of cause, device performance can be an issue. We are recommending iPhones 4+, iPads 3+, Android 4.4+ (5.0+ is even better), MacOS and Windows. We are not testing the framework on Windows Phone, sorry...

Q: Can Pip.WebUI be used to develop hybrid apps?
  - A: Yes, it is one of our goals. We use Cordova ourselves to create hybrid apps for iOS, Android and Windows. In the future version we'll provide more tight integration with Cordova (like native notifications, camera, etc.)

Q: Does Pip.WebUI require a specific REST API implemented on server?
  - A: Yes, to provide non-trivial functionality we have to depend on certain API (we call it "standard" - perhaps, not a good name). We understand, that it is a tricky point for most enterprise vendors. We will continuously work to allow more flexibility in that area. There may be minimum 3 different scenarios: (1) implement certain interface over existing API and plug it under Pip.WebUI controls, (2) implement standard operations on the server in addition to application specific REST API, (3) use microservices from sister-project [Pip.Services](http://www.pipservices.org) to implement require functionality on the server and expose standard API.

Q: Angular 1.5 is almost obsolete. Will there be version on Angular 2 or some other technology?
  - A: Absolutely! This project was born from idea of "Long-term Technical Sustainability". Enterprise systems have much longer life-cycle then consumer products. That's why technology evolution is so important. We are planning to build newer versions utilizing the same concept and slowly updating the design while providing clear migration path to enterprise vendors.

Q: Is there a commercial support for this technology?
  - A: Yes, there is. It is provided by [Conceptual Vision Consulting LLC](http://www.conceptualvisionconsulting.com)
