Use calendar view to get the occurrences, exceptions, and single instances of events in a specified time range from the user's primary calendar or from a different calendar.

If you want to get calendar view for the default calendar use:

```
NSDate *startDate;
NSDate *endDate;

...

[[[[[self.Client getMe] getCalendarView] 
                addCustomParameters:@"startdatetime" :startDate ] 
                addCustomParameters:@"enddatetime" :endDate ] 
                read:^(NSArray<MSOutlookEvent> *events, MSODataException *error) {
            
    }];
```

Otherwise, for a particular calendar, use:

```
NSDate *startDate;
NSDate *endDate;
NSString *calendarId;
...

[[[[[[[self.Client getMe] getCalendars] getById: calendarId] getCalendarView ]
                addCustomParameters:@"startdatetime" :startDate ] 
                addCustomParameters:@"enddatetime" :endDate ] 
                read:^(NSArray<MSOutlookEvent> *events, MSODataException *error) {
            
    }];
```

For more information, see the [integration tests](https://github.com/OfficeDev/Office-365-SDK-for-iOS/blob/master/sdk-objectivec/office365-e2end-tests/office365-e2end-tests/MailTestRunner.m) or the [REST Api Documentation](http://msdn.microsoft.com/en-us/office/office365/api/calendar-rest-operations#GetCalendarView)