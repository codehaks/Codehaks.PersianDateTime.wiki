Welcome to the Codehaks.PersianDateTime wiki!

***

Codehaks.PersianDateTime is a simple package to convert Gregorian dates to Persian dates using .NET Persian Calendar.

**How to use ?**

You can use nuget.org to install this package : 

**PM> Install-Package Codehaks.PersianDateTime**

After adding Codehaks.PersianDateTime name space to you razor views or C# classes you can use it as extension to DateTime object : 
```html
<h3>ToPersianDate :  @DateTime.Now.ToPersianDate()</h3>
<h3>ToPersianDateTime : @DateTime.Now.ToPersianDateTime()</h3>
<h3>ToFullPersianDate : @DateTime.Now.ToFullPersianDate()</h3>
<h3>ToFullPersianDateTime : @DateTime.Now.ToFullPersianDateTime()</h3>
```

***

I hope it would be useful for you. 



