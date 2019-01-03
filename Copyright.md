The copyright field supports date and time formats. Please be aware the date & time format for v1 and v2 of the extension are different, see the examples below:

## Version 1
You can set the date and time in the copyright field by using one of the following examples:
```
Copyright © $(date:yyyy)  
Copyright © $(date:dd MM yyyy)  
Copyright © $(date:M.d.yyyy)  
Copyright © $(date:dd MMMM yyyy HH:mm tt)
```
> For additional date & time formats please see the following [Microsoft Doc](https://docs.microsoft.com/en-us/dotnet/standard/base-types/custom-date-and-time-format-strings).

## Version 2
The extension was re-written using Node JS and is therefore using a different approach to format the date and time.  In this version we are using the [moment js](https://momentjs.com) library and the following format should be adhered to:
https://momentjs.com/docs/#year-month-and-day-tokens

If the following format was originally used in v1:
```
Copyright © $(date:yyyy) $(date:dd.MM.yyyy dd MMMM yyyy HH:mm tt) Example Ltd
```
then the new format utilising moment js will need to adhere to the following structure:
```
Copyright © $(date:YYYY) $(date:DD.MM.YYYY DD MMMM YYYY HH:mm a) Example Ltd
```