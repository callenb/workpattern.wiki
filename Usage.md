## Convenience Methods

`uk_holidays=Workpattern.new("UK Holidays", 2012,40)` will create a Workpattern called "UK Holidays" starting on 1st Jan 2012 and finishing a full 40 years later on 31st December 2052.

`Workpattern.delete("UK Holidays")` will delete the Workpattern called "UK Holidays".

`Workpattern.clear` will delete all Workpatterns that have been created.

`standard_office_hours=Workpattern.get("Standard Office Hours")` will retrieve the Workpattern called "Standard Office Hours" so long as it exists.

`my_array=Workpattern.to_a` will return an array containing all the Workpatterns that have been created.

## Workpattern Class

`new_date=uk_holidays.calc(a_date,60)` will add 60 minutes to the value of a_date which should be a Date or a DateTime object.

`new_date=uk_holidays.calc(a_date,-45)` will subtract 45 minutes from the value of a_date.

### Not Yet Implemented

`uk_holidays.working?(a_date)` will return `true` if the date is a working time or `false` if it isn't

`duration=uk_holidays.diff(a_date,another_date)` will return the number of working minutes between the two given dates.
