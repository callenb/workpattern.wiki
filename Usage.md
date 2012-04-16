## Convenience Methods

`uk_holidays=Workpattern.new("UK Holidays", 2012,40)` will create a Workpattern called "UK Holidays" starting on 1st Jan 2012 and finishing a full 40 years later on 31st December 2052.

`Workpattern.delete("UK Holidays")` will delete the Workpattern called "UK Holidays".

`Workpattern.clear` will delete all Workpatterns that have been created.

`standard_office_hours=Workpattern.get("Standard Office Hours")` will retrieve the Workpattern called "Standard Office Hours" so long as it exists.

`my_array=Workpattern.to_a` will return an array containing all the Workpatterns that have been created.

## Workpattern Class

`new_date=uk_holidays.calc(a_date,60)` will add 60 minutes to the value of a_date which should be a Date or a DateTime object.

`new_date=uk_holidays.calc(a_date,-45)` will subtract 45 minutes from the value of a_date.

`uk_holidays.working?(a_date)` will return `true` if the date is a working time or `false` if it isn't

`uk_holidays.workpattern(:days=>:weekend, :work_type=>Workpattern::REST)` will turn all weekends in the Workpattern range into resting periods.  `uk_holidays.resting(:days=>:weekend)` would do the same.  There is a similar `working` method which just saves having to say what the `:work_type` parameter is.

There are other parameters that can be specified as follows:

`:start` - The first date to apply the pattern.  Defaults to the base date of the Workpattern.

`:finish` - The last date to apply the pattern.  Defaults to the last date of the Workpattern.

`:days` - The specific day or days the pattern will apply to. This references _Workpattern::DAYNAMES_.  It defailts to `:all` which is everyday. Valid values are `:sun, :mon, :tue, :wed, :thu, :fri, :sat, :weekend, :weekday` and `:all`

`:start_time` - The first time in the selected days to apply the pattern.  Must implement `hour` and `min` methods to get the Hours and Minutes for the time.  It will default to the first time in the day (00:00).

`:finish_time` - The last time in the selected days to apply the pattern. Must implement `hour` and `min` methods to get the Hours and Minutes for the time.  It will default to the last time in the day (23:59).

`:work_type` - type of pattern is either working (1 or `Workpattern::WORK`) or resting (0 or `Workpattern::REST`).  Alternatively make use of the `working` or `resting` methods that will set this value for you.

### Not Yet Implemented

`duration=uk_holidays.diff(a_date,another_date)` will return the number of working minutes between the two given dates.