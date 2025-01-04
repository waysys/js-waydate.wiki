# class Month

## Proof of daysInMonths() 

### Specification (VDM)

```
Month : JANUARY ... DECEMBER
-- daysInMonths computes total days in all the months up to 
-- the specified months.
daysInMonths: Month * nat1 -> nat 
daysInMonths(month, year) == 
    calcDaysInMonths(January, month, year, 0);
    
calcDaysInMonths: Month * Month * nat1 * nat -> nat
calcDaysInMonths(currentMonth, finalMonth, year, initialDays) == 
    if currentMonth = finalMonth then initialDays 

    else 
        let 
            days = initialDays + daysInMonth(currentMonth, year),
            nxtMonth = nextMonth(currentMonth)
        in 
            calcDaysInMonths(nxtMonth, finalMonth, year, days)
    measure is not yet specified;
```

```
    /**
     * daysInMonths computes total days in all the months up to 
     * the specified months.
     * 
     * @param {number} month the specified month
     * @param {number} year the year containing the month
     * @returns {number} the number of days in year up to but not 
     *  including the specified month.
     */
    static daysInMonths(month, year) {
        let days = Math.floor((367 * month - 362)/12);
        if ((month > this.FEBRUARY) && Year.isLeapYear(year)) {
            days--;
        } else if (month > this.FEBRUARY) {
            days -= 2;
        }
        return days;
    }
```

### Implementation (Javascript)

```
months = [JANUARY, FEBRUARY, MARCH, APRIL, MAY, JUNE, JULY, AUGUST, SEPTEMBER, 
OCTOBER, NOVEMBER, DECEMBER] 

```
    /**
     * daysInMonths computes total days in all the months up to 
     * the specified months.
     * 
     * @param {number} month the specified month
     * @param {number} year the year containing the month
     * @returns {number} the number of days in year up to but not 
     *  including the specified month.
     */
    static daysInMonths(month, year) {
        let days = Math.floor((367 * month - 362)/12);
        if ((month > this.FEBRUARY) && Year.isLeapYear(year)) {
            days--;
        } else if (month > this.FEBRUARY) {
            days -= 2;
        }
        return days;
    }
```

### Prove

forall month in seq months & VDS.daysInMonths(month) = Month.daysInMonth(month)

```
**Comparison of all 12 values for the specificaition and Javascript implementation.**
|        |              |     |            |
| ------ | ------------ | --- | ---------- |
| Case # | month        | VDM | Javascript |
| 1      | JANUARY      | 0   |          0 |
| 2      | FEBRUARY     | 31  |         31 |
| 3      | MARCH        | 59  |         59 |
| 4      | APRIL        | 90  |         90 |
| 5      | MAY          | 120 |        120 | 
| 6      | JUNE         | 151 |        151 |
| 7      | JULY         | 181 |        181 |
| 8      | AUGUST       | 212 |        212 |
| 9      | SEPTEMBER    | 243 |        243 | 
| 10     | OCTOBER      | 273 |        273 |
| 11     | NOVEMBER     | 304 |        304 | 
| 12     | DECEMBER     | 334 |        334 |

For all values of month, the implementation produces the same values as the specification.

