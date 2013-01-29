## What?

Simple addition and subtraction of minutes on dates taking account of real-life working and resting periods.

This gem has the potential to serve as the engine for scheduling algorithms that are the core of products such as Microsoft Project and Oracle Primavera P6 as well as other applications that need to know when they can perform work and when they can’t.

The mission (if you like) of Workpattern is to provide a Ruby Gem that can do the following as a minimum:

* Define working and resting periods
* Calculate a Date when a Duration in Minutes is added to, or subtracted from another Date
* Calculate the number of working minutes between two Dates - **Not Yet Implemented**
* Return whether a particular Time is Working or Resting

## Install

  `sudo gem install workpattern`

## Getting Started

You can read all about usage [here](https://github.com/callenb/workpattern/wiki/Usage). The first step is to create a **Workpattern** to hold all the working and resting times.  I'll start in 2011 and let it run for 10 years.

  `mywp=Workpattern.new('My Workpattern',2011,10)`

My **Workpattern** will be created as a 24 hour a day full working time.  Now it has to be told about the resting periods.  First the weekends.

  `mywp.resting(:days => :weekend)`
 
then the days in the week have specific working and resting times using the *Workpattern.clock* method, although anything that responds to **hour** and **min** methods will do ...

  `mywp.resting(:days =>:weekday, :from_time=>Workpattern.clock(0,0),:to_time=>Workpattern.clock(8,59))`
  `mywp.resting(:days =>:weekday, :from_time=>Workpattern.clock(12,0),:to_time=>Workpattern.clock(12,59))`
  `mywp.resting(:days =>:weekday, :from_time=>Workpattern.clock(18,0),:to_time=>Workpattern.clock(23,59))`

Now we have the working and resting periods setup we can create our intial date ... 

  `mydate=DateTime.civil(2011,9,1,9,0)`

... and just add 32 hours as minutes (1920) to our date.

  `result_date = mywp.calc(mydate,1920) # => 6/9/11@18:00`

## Contact
* [email:      barrie@callenb.org](mailto:barrie@callenb.org)
* [twitter:    @callenb](http://twitter.com/callenb)
* [google+:    +callenb](https://plus.google.com/101264240414602712792/about)
* [Linked-In:  Barrie Callender](http://uk.linkedin.com/in/barriecallender)
 