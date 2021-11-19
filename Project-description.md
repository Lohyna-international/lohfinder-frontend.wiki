# Tools and frameworks
Presentation layer (frontend) of the Lohfinder app will be developed with Flutter - Google's UI toolkit for building cross platform applications for mobile, web, desktop and embedded devices from a single codebase.

Our initial aim is to build a web app, but with Flutter it will be quite easy to create, for example, mobile app without any changes in business logic of the app.

For the application’s state management the BLoC pattern will be used. BLoC stands for **B**usiness **Lo**gic **C**omponent. In short, the rules of the pattern are that **Business Logic** needs to:

* be moved to one or several BLoC s,

* be removed as much as possible from the Presentation Layer. In other words, UI components should only worry about the UI things and not about the business,

* rely on exclusive use of Streams for both input (Sink) and output (stream),

* remain platform independent,

* remain environment independent.

Basic designs of each page were built with Figma. Here is link to the main design file of the project: https://www.figma.com/file/SNV97aqV8h10CFNzmFmvP6/Lohfinder?node-id=0%3A1

Currently supported platform is Web. Possibly supported platform in future are Android and iOS.