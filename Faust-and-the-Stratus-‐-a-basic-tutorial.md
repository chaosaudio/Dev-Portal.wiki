# Introduction
It sounds so COOL - build your OWN effects for your Stratus!!! Using "Faust" no less!!!

But what does it really mean? 

Well, here I'm going to take you through...

* the creation of a Stratus-compatible effect algorithm in Faust, 
* installing it on your pedal
* testing it with the **9 Knob** tester effect

... without you having to pre-install _anything_ else on your computer or your pedal.

Then, in a more advanced section, I'll take you through installing Faust and building and testing your effect locally before committing it to your pedal.

We _won't_ be covering UI design here - we'll have a separate page for that in the future.

The sections will appear as I go through the steps myself, so if you get here early you may not have all the steps yet

# Prerequisites

There are a few prerequisites to getting the most out of this WiKi:

* You need to be using UN*X in some form, because the effect installer is a UN*X shell script. Linux is the obvious choice, but
the installer also works on Macs (because Macs are actually UN*X-based), and even [Windows has Linux support now](https://learn.microsoft.com/en-us/windows/wsl/install). 

  If you got this far, you probably know already that even your Stratus pedal is running Linux ... it _is_ feasible (but not yet fully supported) to run the installer script on the Stratus itself! We'll cover that in the advanced section!

* You need to have signed up to the Chaos Stratus developer program, by which means you will have been given the necessary password to access your pedal's Linux system.
* You need to have become a Beta tester for the Chaos Stratus Android or IOS app - because that's where you will find the **9 Knob** test effects.
* Oh, and you probably need a pedal too!!!

# The Effect
The effect we are going to use ... is a 5-band semi-parametric EQ for bass, inspired by the Eden World Traveller Plus WT-400 - i.e. the amp sitting next to me on my desk!

Eden were very helpful in the their doc, describing the parameters of the EQ controls in enough detail to eliminate most guesswork:

* A bass shelf control (low shelf) with its knee at about 30hz, and a boost/cut range between -15db and +15db
* Three pairs of knobs for three bands of parametric EQ: a frequency control between a minimum and maximum level, and a boost/cut range between -15db and +15db. The Eden doc says that the "Q" factor is a constant 1, _and_ that this represents a one octave bandwidth. However [this very useful reference](https://www.ranecommercial.com/legacy/note170.html) begs to differ. What to do then? Well, given the varying definitions of what "Q" is, I've gone for the "one octave" statement and used the resulting "Q" factor derived on that reference page - 1.414. The three banks are:

  * Lows  - 30hz to 300 hz, centered at 165hz
  * Mids  - 200hz to 2Khz, centered at 1.1Khz
  * Highs - 1.2Khz to 12Khz, centered at 6.6Khz

* A treble shelf control (hi shelf) with its knee at about 2Khz, and a boost/cut range between -15db and +15db

There is also an "Enhance" control - we aren't gonna try and model that here, but we _will_ add a "Blend" control to allow us to mix the incoming clean signal into the EQ'd output.

## The DSP Code
Without further ado, here is the code

```
// Stratus declares
declare stratusId "55631e3a-94f7-42f8-8204-f5c6c11c4a21";
declare stratusVersion "0.1.0";
declare filename "semiparambasseq.dsp";
declare name "semiparambasseq";

// The ubiquitous import
import("stdfaust.lib");

// Slider (Knob) functions when this has its own UI
live_eq_slider(O,L,C,H)  = hslider("[%O]Freq[style:knob][stratus:%O]",C,L,H,0.1);
live_level(O) = hslider("[%O]Gain[style:knob][stratus:%O]", 0, -15, 15, 1);
live_blend(O) = hslider("[%O]Blend[style:knob][stratus:%O]", 0.5, 0, 1, 0.01);

// Slider (Knob) functions while we use the 9KNOB test effect UI
knob9_eq_slider(O,L,C,H) = hslider("[%O]Freq[style:knob][stratus:%O]",5,0,10,0.1) : *((C-L)/5) : +(L);
knob9_level(O) = hslider("[%O]Gain[style:knob][stratus:%O]", 5,0,10,0.1) : -(5) : *(3);
knob9_blend(O) = hslider("[%O]Blend[style:knob][stratus:%O]", 5,0,10,0.1)  : *(0.1);

// Which of the above we actually want to use at the moment
eq_slider(O,L,C,H) = knob9_eq_slider(O,L,C,H);
level(O) = knob9_level(O);
blend = knob9_blend(8);

// The individual filters with correct Stratus ordering:
//
//   0: LOW Freq     1: MID Freq        2: HI Freq
//   3: LOW Level    4: MID Level       5: HI Level
//   6: Bass Shelf   7: Treble Shelf    8: Blend
//
// (and some Faust UI orgaization)
//
lows =   hgroup("[11]Low",    fi.peak_eq_cq(level(3),eq_slider(0,30,165,300),1.414));
mids =   hgroup("[12]Mid",    fi.peak_eq_cq(level(4),eq_slider(1,200,1100,2000),1.414));
high =   hgroup("[13]High",   fi.peak_eq_cq(level(5),eq_slider(2,1200,6600,12000),1.414));
bass =   hgroup("[10]Bass",   fi.lowshelf( 1, level(6), 30));
treble = hgroup("[14]Treble", fi.highshelf(1, level(7), 2000));

// A bit of consolidation (and more Faust UI organization)
EQ = hgroup("Eden WT-400", bass : lows : mids : high : treble);

// Finally, the process
process = _ <: (EQ : *(blend)), *(1 - blend) :> _;
```

Firstly just paste that into [the online IDE](https://faustide.grame.fr/) and play away!

## Explanation
So first off a disclaimer - this is likely NOT the ideal implementation of the Eden EQ. That would take a lot of proper modelling and is frankly WAY outside of my current skill set.

Instead this is a "how would I get a basic emulation of the Eden EQ ergonomics using Faust and Stratus" - which turned out to be pretty straightforward!

We'll get the guts out of the way first:

* The three semi-parametric EQs have a direct equivalent [simple library function delivered with Faust](https://faustlibraries.grame.fr/libs/filters/#fipeak_eq_cq)
* As do the two shelf filters: [low](https://faustlibraries.grame.fr/libs/filters/#filow_shelf) and [high](https://faustlibraries.grame.fr/libs/filters/#fihigh_shelf)

You can read the doc and do the workshops to know more, so, frankly, that's about all I'm saying about those!

The rest of the code is structured as-is for the following features:

* Sliders, in order to provide user controls for shelf filter levels and PEQ center frequencies and levels
* Functions to create those rather than having to repeat large blocks of code (DRY!)
* _Two_ sets of those functions - one for when we go live, the other catering for the 9 Knob tester constraints
* A way to easily choose which set to use
* Metadata to make sure that we link the Faust code with the Stratus UI correctly
* Some pretty-fying of the Faust IDE UI to make it look nice, and be easy to interact with while testing in the IDE
* And, finally, wiring together the various parts to produce the DSP pipeline that implements the EQ

We'll cover each of those in the following sections.

### The `declares` at the top
We'll start easy - it's fairly obvious what those are, but you should have at least:

* `stratusId` - the UUID that your UI references - for the 9-Knob, use `55631e3a-94f7-42f8-8204-f5c6c11c4a21`. When you create your own UI on the (not yet available) Chaos Developers admin page, you'll be assigned the UUID that you should use.
* `stratusVersion` - this should match the version of your UI, except for the 9-Knob which doesn't need one
* `name` - if you create a file in the Faust IDE and name it something sensible, then Faust will assign a value to this.

You can add other declarations - but they will be totally ignored by the Stratus.

### The `import` statement
Just about EVERYTHING needs to import `stdfaust.lib`. If you need other stuff, you can import here as well. See the Faust doc for all the available libraries.

### The `process` at the bottom
It will now behoove us to work from the bottom up, since that allows us to incrementally drill down into the code!

_Literally_ everything Faust needs a `process`.

This one should be pretty self explanatory, but allow me to explain.

```
//        A B C D      E      c F     G     f H I
process = _ <: (EQ : *(blend)), *(1 - blend) :> _;
```

* `A` - that's the input signal!
* `B` - and _that_ splits it in two (each with the same "power" as the original) and passes those two onto the next stage
* Everything from `C` to `c` is applied to one of the two signals
  * `D` - runs the signal through something called `EQ` (more later - but I'm betting you have guessed what that might do)
  * `E` - multiplies the resulting "eq'd" signal by the `blend` factor (spoiler, the `blend` factor has a value between 0 and 1)
* Everything between `F` and `f` is applied to the other signal
  * `G` - multiplies the signal by `1` _minus_ `blend` 
* `H` - takes the two resultant signals (each scaled by reverse amounts of `blend`) and adds them together into one signal (the ultimate effect being that the sum of the `blend` actions is 1, but with configurable amounts of each signal making up that 1 - hence the name `blend`)
* `I` - and that's your output signal

So the process is actually a pretty clear statement of what we want to do: apply some EQ to the signal and blend it with the original clean signal.

### The `EQ`
Going one (functional) line up, we are defining what that `EQ` step in the `process` actually does!

```
EQ = hgroup("Eden WT-400", bass : lows : mids : high : treble);
```

So, first off, the `hgroup` function call has _no effect whatsoever on how the algorithm works!_ _And_ it has no effect whatsoever on how the eventual Stratus effect _appears_ in the mobile app. _But_ it makes for a nice sensible control organization in the Faust IDE while we are developing it. The same goes for the label passed as the first argument to the `hgroup` function.

The second argument is the interesting bit - and you will see that it is a Faust pipeline that sequentially applies ... surprise surprise ... different EQ adjustments to the signal (the signal being implied by the context in which the `EQ` variable is used - i.e. the first of our split signals in the `process`). The signal passes from one stage to the next in a nice straight line! It _may_ be that this is a bit simplistic but, as I said, I'm no audio engineer, and, anyway, we're 'just' looking at a demo effect here.

### The parts of the `EQ`
And again, quelle bonne surprise, a few lines further up sees those `EQ` stages individually defined - but now it gets interesting!

Again, you can pretty much ignore the surrounding `hgroup` function calls, although note that starting a label with the construct `[n]` will allow you to make sure that your groups appear in n-order in the Faust UI.

Now, each EQ stage uses a function of the `fi` Faust library as its implementation - I already linked to the doc of these functions above.

The `peak_eq_cq` function takes three arguments (well, four actually - the implied fourth here is the signal):

* The boost/cut level,
* The center frequency
* The Q factor

Referring back to the Eden documentation, the boost/cut level ranges between -15 and 15 DB, and the frequency range is different for each PEQ bank, while the Q factor is that derived from our useful reference page.

And so you see the arguments to these `peak_eq_cq` function calls are:

* The result of a call to a `level` function (which is passed only _one_ constant integer - and unique for each use! - _odd_, no?)
* The result of a call to an `eq_slider` function - the first integer argument is as "odd" as in the previous point, but the other three should look familiar from the Eden doc - low, center, and high frequency values for each PEQ bank
* A constant Q factor of 1.414

Similarly the `shelf` functions take three (four!) arguments:

* The 'order' or number of 'poles' for the filter - oh crumbs I dunno! Suffice to say that this _crudely approximates_ to how steep the slope from the 'knee' frequency is, with 1 being the steepest, and that's what we want (or we hear no difference, frankly!)
* The level, as with the PEQ controls: -15 to 15 DBs
* the knee frequency

So, the knee frequency on the Eden is fixed for these filters (and, anyway, we're running out of Stratus knobs here!) and the "order" is constant as far as I can tell, so the only varying value is the level. Therefore we call that `level` function again with that weird unique constant integer as its sole argument...

#### That odd/weird integer
Spoiler - it's the index number of the Stratus knob that will provide the input for that particular parameter. 

The comments _just_ above the EQ stage definitions show what those button assignments are - so, even _live_ this thing is gonna have 9 knobs!

### A bit of function indirection
The next 3 functional lines provide a useful simplicity for an issue that you _are_ going to come across while developing - the 9 Knob development effects have a fixed set of parameters on each knob - as I mentioned before: 0 to 10 in 0.1 increments. On the other hand, your 'live' effect is likely to parameterize each knob specifically for its purpose.

This effect is a perfect demonstration of that: take the ubiquitous `level` control - live it should be -15 to 15 in 1 DB increments. So, to make that work when using the 9-Knob, I have to scale the `level` by subtracting 5 from it, and then multiplying by 3. It's probably not worth adjusting the step value - it ends up as 0.3 instead of 1 here, but we can live with that.

Similarly the frequency ranges of the PEQ banks need to be adjusted when using the 9-Knob tester. The following formula gives the mathematical relationship between the values used by Eden (though is probably too pure for a real model):

```
Frequency = LowFrequency + (KnobValue / 5) * (CenterFrequency-LowFrequency)
```

Now, the ACTUAL behaviour of Faust sliders incorporates the scaling based upon the values you give it - and here I make a HUGE assumption... that Stratus knobs behave that way too. So, when live, we don't need that scaling - its incorporated into the individual parameterization of the knobs.

The upshot of which is, when switching from 9-Knob to live, we have to refactor our code??? NO THANK YOU!!!

Instead, let's take advantage of Faust again - let's have TWO sets of functions for each input variant: PEQ, Level, and Blend - one that exploits native Faust control parameterization, and one that scales the 9-Knob static configuration - and we'll just change which set we use based upon which configuration we are testing. Faust will completely eliminate the unused functions from our generated C++ code.

So those three lines allow our _real_ work that is below those lines to remain as-is, because they simply assign an actual implementation to the functions we call in the "real work" code.

As presented here in the source code, we are currently using the 9-Knob variants.

### The Stratus controls

So, as noted in the previous section, we have TWO sets of Stratus controls - one for the eventual live effect, and one for testing it with the 9-Knob test UI - and the way the code is configured at the moment, it's the 9-Knob versions that are being used.

We also noted that these controls boil down to three 3 fairly straightforward Faust functions - but the way these are written are crucial to getting the controls of the Stratus UI (or midi mappings) hooked up to the correct inputs of the Faust effect algorithm.

Just to be contrary, we'll look at the _live_ functions - because they are sightly simpler:

```
live_eq_slider(O,L,C,H)  = hslider("[%O]Freq[style:knob][stratus:%O]",  C,   L,  H, 0.1);
live_level(O) =            hslider("[%O]Gain[style:knob][stratus:%O]",  0, -15, 15, 1);
live_blend(O) =            hslider("[%O]Blend[style:knob][stratus:%O]", 0.5, 0,  1, 0.01);
```

* The `live_eq_slider` function is used to provide the center EQ inputs to the PEQ banks. 
  
  The `O` parameter is the Stratus effect UI knob index number, while the other three provide the center, high, and low frequencies for the
  control. All such controls have a step of 0.1hz.

  The key to linking up the control to a Stratus UI button is the label. All parts of the label that are within square brackets are label
  metadata that the Faust compiler will parse and make available to the CPP code. The `[%O]` and `[style:knob]` metadata items are purely
  for the looks of the Faust IDE UI - as is the label itself.
  
  The `[stratus:%O]` item, however, creates the link between the Stratus UI and the effect input, the `%O` syntax telling the Faust compiler
  to use the `O` parameter as the value of the `stratus` metadata item.

And that's it, really - the other two functions follow the same pattern. The `9 Knob` versions are exactly the same but with the value scaling that I previously described. For details of the `hslider` arguments and the other UI controls that the Stratus supports, take a look at the [Faust documentation](https://faustdoc.grame.fr/manual/syntax/#user-interface-primitives-and-configuration). 

So, there you have it - a Faust DSP file that is ready to compile and use as a Stratus effect. Onto that compilation, then!

# Building/Installing - the EASY way
There are a few ways that you can advance from this point, but we're going to start with the absolute most straightforward way:

## The ... "do something with my DSP" ... panel in the IDE

I mean this:
![image](https://github.com/chaosaudio/Dev-Portal/assets/12625370/cc4eda41-ee99-4cbd-8b81-10711352219e)

It's a _bit_ daunting but hopefully, this'll make it clearer:

* *Run* - i.e. make your effect active in the IDE "effect chain" (we'll call it that - there is probably another really technical name). Click on that and, firstly, you'll see this in the DSP tab, bottom center:

  ![image](https://github.com/chaosaudio/Dev-Portal/assets/12625370/5606eb38-36e6-412d-9dbc-195b2bee9066)

  If you do, then you can start the little audio player at the top right part of the IDE:
  
  ![image](https://github.com/chaosaudio/Dev-Portal/assets/12625370/b256988e-8cb8-4f21-a2e2-3681146deff1)

  and then change the input values of the knobs to hear your effect take ... effect. 

  You can drop audio files onto the audio player to use different sounds. Because this is a bass effect, I recorded myself playing a bassline that covered the dynamic ranges I was interested in and then looped that in the audio player to see if what I got was what I expected (no I'm _not_ sharing that audio with you - there is a reason I have a tee-shirt that proclaims me "World's _OKest_ Bass Player"!)

* *Export* - well, that's a bit tough to explain because it's behaviour is a bit weird, to be honest... we'll come back to it.
* *Share* - basically you get a shareable URL that you can send to collaborators
* *Upload* - load a DSP file or Faust project from your computer into the IDE
* *Save* - download your DSP (well, actually, your full project)
* *Docs* - open a tab on the Faust library docs site

And now the really interesting ones!

* **The "Truck"** - the truck brings up a dialog where you can enter a name for your DSP file, a "Platform", and an "Architecture".
  
  If you  expand the "Platform" selection list you will see an impressive number of platforms that the IDE supports - one of which is ... **chaos-stratus**! Select that.

  The "Architecture" selection will then list only one option - **effect-installer** - well, it's pretty obvious what that is!

  You would then click on the **Compile** button, and _then_ on the **Download** button to get your effect installation package downloaded to your computer!

* Finally, back to **Export** - that SEEMS to rerun the compile and export of the latest platform and architecture selected in the "Truck" dialog.

## Installation

Assuming you actually _did_ what it says above, you will now have a zip file somewhere sensible on your computer. The next steps are then straightforward ... if you have some kind of UNIX shell command line available to you: Linux, Mac, Windows with [WSL](https://learn.microsoft.com/en-us/windows/wsl/install), Windows with MSYS/MinGW or Cygwin installed ... or even the pedal itself (see the section after).

* Unzip it somewhere sensible (it's best if that somewhere is a new folder)
* Bring up a terminal/console window with that "somewhere sensible" as its working directory
* Plug your Stratus into the computer via USB
* Run the command `install`
* Enter the Stratus password when you are prompted for it

Assuming that all went well, your effect is now installed on your Stratus under the UUID that you specified in the `stratusId` metadata item of the DSP file. So you can now access that effect via the mobile app effect UI that bears the same UUID.

If that _didn't_ go well, take a look at the **README.txt** file that is delivered with the installer, which explains more about how the installer works and how to fix common things that might go wrong.

That's the easy way, then. Next we'll cover more flexible but more complex ways to develop and install effects.

### Installation on directly on the pedal
There are MYRIAD ways to do this - the README.txt file covers some, but I'm going to cover the absolute friendliest that I have come across.
It requires a browser that can install [this extension](https://chromewebstore.google.com/detail/secure-shell/iodihamcpbpeioajjeobimgagajmlibd) - i.e. Chromium-based. If that isn't your case, look for an extension that provides SSH and SFTP/SCP features, and adapt the following to that.

So, 

* Install whatever extension you are going for. I'm assuming "Secure Shell" for Chrome. Make sure that, in the extension settings, set select **URI Handlers** and click the **Register protocol handlers** button:
  
  ![image](https://github.com/chaosaudio/Dev-Portal/assets/12625370/709948c3-97ca-49f9-9d74-66bb60c5c665)

* Connect your pedal to your computer via USB
* Copy this URL sftp://root@stratus.local to the browser address bar, hit enter, and enter the Stratus password when prompted
* A screen will appear that should look like this:
  
