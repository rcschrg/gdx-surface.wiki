The interface `Content` might be the most interesting class for you. Most of the things which will be displayed at some time have to be be in an implementation of `Content`. Lets take a short look at a raw implementation:
```java    
class Co implements Content {
   
   @Override
   public void onBind(ScreenContext screenContext) {
            
   }

   @Override
   public void onActivate(ScreenId predecessor, InputMultiplexer inputHandler) {

   }

   @Override
   public float onDeactivate(ScreenId successor, InputMultiplexer inputHandler) {
      return 0;
   }

   @Override
   public void onUpdate() {

   }

   @Override
   public void onRender() { 
   
   }

   // lifecycle methods
   @Override
   public void onPause() { }
   @Override
   public void onResume() { }
   @Override
   public void onResize(int width, int height) { }
   @Override
   public void dispose() { }
}
```
* (onRender) Will get called every frame. Its meant to put your rendering code there.
* (onUpdate) Will get called every frame. Its meant to put your updating code there.
* (onDeactivate) When the screen is active and gets deactivated this method gets called. You can return a number to delay the deactivation.
* (onActivate) Called when the screen gets activated.
* (onBind) The method gets called after the content has been passed to a screen and added to the app. This means the whole context is known in this method. To access this context you should use `ScreenContext`.