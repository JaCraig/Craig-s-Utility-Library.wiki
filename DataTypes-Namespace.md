DataTypes is, well, rather large. It contains a couple hundred extension methods, helper classes, a data mapper, data type converter, code generation, AOP system, etc. So I'm not going to cover everything in here but I will cover the big things:

* [[AOP System|AOP System]]
* [[Cache|Cache]]
* [[Code Generation|Code Generation]]
* [[Conversion|Conversion]]
* [[Data Mapping|Data Mapping]]

## Extension Methods
Along with the items above there are a number of extension methods (a couple hundred anyway). In order to use them simply add:
`using Utilities.DataTypes;`
With that you've added a number of extension methods.

**Array Extensions**

Clear:

    int[] MyArray=new int[]{1,2,3,4,5};
    MyArray.Clear();                      //MyArray is empty after this call

Concat:

    int[] Array1=new int[]{1,2,3,4,5};
    int[] Array2=new int[]{6,7,8,9,10};
    int[] Array3=new int[]{11,12,13,14,15};
    int[] FinalArray=Array1.Concat(Array2,Array3);   //FinalArray will contain the numbers 1 through 15

**DateTime Extension**

AddWeeks:

    DateTime Result=DateTime.Now.AddWeeks(-1);   //This returns the day one week ago.

Age:

    int Result=new DateTime(1900,1,1).Age(new DateTime(2000,1,1));  //The result is the number of years difference between the two dates (100)

BeginningOf:

    DateTime BeginningOfWeek=DateTime.Now.BeginningOf(TimeFrame.Week);    //Gets the beginning of the week
    DateTime BeginningOfDay=DateTime.Now.BeginningOf(TimeFrame.Day);      //Gets the beginning of the day
    DateTime BeginningOfMonth=DateTime.Now.BeginningOf(TimeFrame.Month);  //Gets the beginning of the month
    DateTime BeginningOfQuarter=DateTime.Now.BeginningOf(TimeFrame.Quarter,new DateTime(2010,1,1)); //Gets the beginning of the quarter. It defines the beginning of quarter 1 as 1/1/2010.
    DateTime BeginningOfYear=DateTime.Now.BeginningOf(TimeFrame.Year);   //Gets the beginning of the year

DaysIn:

    int NumberOfDays=DateTime.Now.DaysIn(TimeFrame.Month);    //Gets the number of days in the month. It uses the same TimeFrame enum as BeginningOf and thus can do week, month, year, etc.

DaysLeftIn:

    int DaysLeft=DateTime.Now.DaysLeftIn(TimeFrame.Month);    //Gets the number of days left in the month.

EndOf:

    DateTime EndOfWeek=DateTime.Now.EndOf(TimeFrame.Week);    //Gets the end of the week
    DateTime EndOfDay=DateTime.Now.EndOf(TimeFrame.Day);      //Gets the end of the day
    DateTime EndOfMonth=DateTime.Now.EndOf(TimeFrame.Month);  //Gets the end of the month
    DateTime EndOfQuarter=DateTime.Now.EndOf(TimeFrame.Quarter,new DateTime(2010,1,1)); //Gets the end of the quarter. It defines the end of quarter 1 as 1/1/2010.
    DateTime EndOfYear=DateTime.Now.EndOf(TimeFrame.Year);   //Gets the end of the year

Is:

    bool Result=DateTime.Now.Is(DateCompare.InFuture);   //Determines if this is in the future or not
    bool Result=DateTime.Now.Is(DateCompare.InPast);     //Determines if this is in the past or not
    bool Result=DateTime.Now.Is(DateCompare.Today);      //Determines if this is in today or not
    bool Result=DateTime.Now.Is(DateCompare.WeekDay);    //Determines if this is a week day or not
    bool Result=DateTime.Now.Is(DateCompare.WeekEnd);    //Determines if this is a week end or not

LocalTimeZone:

    TimeZoneInfo LocalTimeZone=DateTime.Now.LocalTimeZone();  //Gets the local time zone information

SetTime:

    DateTime Result=DateTime.Now.SetTime(11,0,0);                  //Sets the time to 11:00:00 AM
    DateTime Result=DateTime.Now.SetTime(new TimeSpan(11,0,0));    //Sets the time to 11:00:00 AM

To:

    DateTime Result=DateTime.Now.To(TimeZoneInfo.Utc);    //Converts the DateTime to UTC
    int UnixTime=DateTime.Now.To();                       //Converts the DateTime to Unix time
    DateTime Result=15734894.To();                        //Converts from Unix time to a DateTime object

ToString:

    string Result=DateTime.Now.ToString(new DateTime.Now.AddDays(-1));   //Returns "1 day from now"

UTCOffset:

    double Offset=DateTime.Now.UTCOffset();    //Gets the UTC offset for the DateTime object

**Delegate Extensions**

Async:

    new Action(()=>{ ... }).Async();    //This starts the action in a new thread.

Raise:

    new Func<int,int>(x=>x).Raise();    //This safely runs the Func (useful if you don't know if it's null, etc).

**Exception Extensions**

ToString:

    new Exception("Example message").ToString("Error occurred within the application:");

The above outputs a string version of the Exception. It includes the exception message, type, data, stack trace, source, target site, etc. Useful mostly for logging purposes.

**Generic Object Extensions**

Chain:

    MyObject.Chain(x=>x.Function(),100);    //This check if MyObject is null, if it is not it runs the Func/Action provided. If it is, it returns the default value supplied.

Execute:

    new Func<int>(()=>5).Execute();   //This will attempt to run the Func multiple times. Really only useful when you expect the Func may fail.

Check:

    Object.Check(new ClassType());    //This checks if the object is null and if it is, returns the default value provided.

You may also specify a predicate to check against the object instead of the default of checking if it is null.

Is:

    bool Result=5.Is(x=>x>5);    //Check the value against the predicate, returning the result.
    bool Result=5.Is(5);         //Checks if the value is equal to the object specified.

Times:

    IEnumerable<string> Result=10.Times(x=>x.ToString());    //This will run the Func 10 times, outputting the numbers 1 through 10 as strings

