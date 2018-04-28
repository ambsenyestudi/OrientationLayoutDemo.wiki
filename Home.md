Skining and responsive layout on Xamarin forms is a topic that has always interested me.
Xamarin Forms is a great framework and suits many purpuses but often layout, and styles are forgoten.
Let's see how to do make it here

I had to create a behavour that triggered a command every time the orientation changed.
My first idea was to create a behaviour at a ContentPage level, needless to say I had no sucess. So on my second atempt I implemented the behavour at grid level making it work.
The Algorithem is not too sofitsticated it just mesures if the grid size is higher that 400 px wide.

Then I hade to implement templates for eacho orientation, so I just implemented a home page that has a Content view in it.
The important part here is that I used DynamicResource instead of static. 
So In may App.xaml I have 3 resources:

1. OrientationTemplate (container for dinamic resource)
2. VerticalOrientationTemplate
3. HorizontalOrientationTemplate

So from my viewmodel when the orientation command is triggered I just change the App.Current.Resources OrientationTemplate, from vertical to horizontal depending on orientation.

That is about it, I hope it was useful.

