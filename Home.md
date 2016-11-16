Welcome to the Sounds wiki!

# The initiation of the Sound object

**`Sound(frequency1, frequency2, duration, amplitude, rate)`**

Creates a sound object

* `frequency1` -- the frequency of the first channel (default **0**)
* `frequency2` -- the frequency of the second channel (default **0**)
* `duration` -- the duration of the created sound object in ms (default **2 s or 2 000 ms**)
* `amplitude` -- the amplitude of the sound signal **_in range of 0...1_** (default **1**)
* `rate` -- the rate of the sound (default **44100 s^{-1}**)

## Important variables inside

* `self.rate`
* `self.duration`
* `self.frequency2`
* `self.frequency1`
* `self.amplitude`
* `self.sound` -- a NumPy array that represents the sound itself

# Functions and features

## Adding possibility

It is possible to simply add the sound objects:

    >>>a=Sound(440)
    >>>b=Sound(440)
    >>>c=a+b
    >>>c.duration
    4000

## Scalar multiplication

The sound object multiplication by _n_ will make the duration of the sound _n_ times longer:

    >>>5*Sound().duration
    100000

## Play()

Creates a temporary file and uses aplay to play it **(works only on Linux platforms!)**

## Write(path,rrate=None)

Writes the sound into a file

`rrate` -- the rate of the written sound


## add(nsound)

Mixes up two sounds into one sound

    >>>a=Sound(400)
    >>>b=Sound(800)
    >>>a.add(b)
    >>>a.normalize()
    >>>a.duration
    2000

Unfortunately, the function cannot define a new frequency and it is also **essential to normalize the sound after the summing**


## normalize(amplitude=1)

Makes the sound objects ready-to-use after the `add` function

##radd(newersound,time=0)
Adds two sounds so that somewhere on the ''middle'' of the new sound there will be the mixed signal from the end of the sound object and the beginning of the `newersound` sound object 

* `time` -- the duration of the common mixed part

