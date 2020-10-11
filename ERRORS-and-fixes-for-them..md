# DATABASE ERRORS

## repost error

### errors
`ERROR: check your database config file. mysqlerror: Unknown column 'repost' in 'field list'`
or
`ERROR: check your database config file. mysqlerror: Unknown column 'repostauthor' in 'field list'`
### fix

The fix to this error is to go into your posts table and add both `repost` and `repostauthor` to the table structure. If you have `repost` then add `repost author` and vice versa.
`repost` needs to be a `INT` for 1 or 0
and `repostauthor` needs to be `TEXT`.


## session start errors
### errors

Notice: session_start(): A session had already been started - ignoring
### fix
No fix is needed as this is Sugar performing normally and doesn't hurt your system at all.

## Undefined profile_picture

### errors
Undefined index: profile_picture in

### fix

Your profile picture is missing in your files which will also show this ![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACMAAAAfCAYAAABtYXSPAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAAEnQAABJ0Ad5mH3gAAAEzSURBVFhH7daxS4ZAHMbx/sDDKbitSXi31laDtlvfza3l3W1yMLAh5F2CcBCRJgddJFRcRJ7ufA1DPM0QlLgvnIq86If7IbxX2FEKI0thZI1iCCGrLcMwuqfOJ8WslWVZ3dV8CiNrp5iPRxw0AsrOW2M+8XSngVCGcz29M3Ecw/M86Rq2CFPwQ/F8j2tCwYSEN4UJggCO47TnsTVsEeb49gpGL+O5UOYxYzsgaxFG0/rxfLcZRryY6CbCPWCYdcIt/4p0M9x+TAUnhKbOATrMbns2w7TH+h3Hm35ccxjXdZGmKaqqQtM0qOsaeZ4jSZLuV33LMbzi5QGUI8S4pjBRFMG27fbzFtdlWSLLMvi+394f9ifMz6YwS1MYWf8LI/4qioestX7bKGarFEaWwsjaEQb4AjMWNugLPMUTAAAAAElFTkSuQmCC) please fix your profile picture by going into settings then profile picture.