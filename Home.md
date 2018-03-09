# MonthCalendar Object

Creates a **MonthCalendar** instance.

## Syntax

<pre>
new MonthCalendar();
new MonthCalendar(<i>date</i>);
new MonthCalendar(<i>year</i>, <i>month</i>[, <i>firstDayOfWeek</i>]);
</pre>

### Parameters

<dl>
  <dt>date</dt>
  <dd>
    <p>A <code>Date</code> object.</p>
  </dd>
  <dt>year</dt>
  <dd>
    <p>Integer value representing the year. Values from 0 to 99 map to the years 1900 to 1999.</p>
  </dd>
  <dt>month</dt>
  <dd>
    <p>Integer value representing the month, beginning with 0 for January to 11 for December.</p>
  </dd>
  <dt>firstDayOfWeek</dt>
  <dd>
    <p>Optional. Integer value representing the first day of the week, beginning with 0 for Sunday to 6 for Saturday.</p>
  </dd>
</dl>

## Return Value

A new <code>MonthCalendar</code> object.

## Exceptions

#### TypeError

Thrown if the <code>year</code> or <code>month</code> or <code>firstDayOfWeek</code> parameters are not a number type.

#### RangeError

Thrown if the <code>year</code> and <code>month</code> parameters results in an invalid combination.

Thrown if the <code>firstDayOfWeek</code> parameter is out of range of valid values (0&ndash;6).

