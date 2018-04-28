Skining and responsive layout on Xamarin forms is a topic that has always interested me.
Xamarin Forms is a great framework and suits many purpuses but often layout, and styles are forgoten.
Let's see how to do make it here

I had to create a behavour that triggered a command every time the orientation changed.
My first idea was to create a behaviour at a ContentPage level, needless to say I had no sucess. So on my second atempt I implemented the behavour at grid level making it work.
The Algorithem is not too sofitsticated it just mesures if the grid size is higher that 400 px wide.

Then I hade to implement templates for eacho orientation


