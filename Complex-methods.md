The more complex method in that application is the method por assign a new engineer to the calendar and accomplish the 3 business rules requireds. I attach here the code and I am going to comment the code.

The first that I have in the method is looking for the first free date, that is becouse user don't select the date, the system will have to find the first free date after current date.

**Logic**
```c#
        public DateTime getFirstFreeDate()
        {
            DateTime res = DateTime.MinValue;
            BAU.Data.Calendar context = new BAU.Data.Calendar();
            res = context.getLastUsedDate();
            if (res == DateTime.MinValue)
                res = DateTime.Now;
            return res;
        }
```
**Data**
```c#
        public DateTime getLastUsedDate()
        {
            DateTime res = DateTime.MinValue;

            using (var context = new ApplicationDbContext())
            {
                Models.Calendar query = (from cal in context.Calendar
                                         orderby cal.Date descending, cal.Shift descending
                                         select cal).FirstOrDefault();
                if ((query != null) && (query.Shift == (int)ShiftsTypes.Morning))
                {
                    res = query.Date;
                }
                else if ((query != null) && (query.Shift == (int)ShiftsTypes.Afternoon))
                {
                    res = query.Date.AddDays(1);
                }
                return res;
            }
        }
```

Once we have the date, we have to know the shift(morning or afternoon). For that we use the next method:

**Logic**
```c#
        public ShiftsTypes getFreeShiftDay(DateTime date)
        {
            BAU.Data.Calendar context = new BAU.Data.Calendar();
            return context.getFreeShiftDay(date);
        }
```
**Data**
```c#
        public ShiftsTypes getFreeShiftDay(DateTime date)
        {
            ShiftsTypes res = 0;

            using (var context = new ApplicationDbContext())
            {
                List<Models.Calendar> query = (from cal in context.Calendar
                                               where cal.Date.Year == date.Year && cal.Date.Month == date.Month && cal.Date.Day == date.Day
                                               select cal).ToList<Models.Calendar>();
                if (query.Count == 0)
                {
                    res = ShiftsTypes.Morning;
                } else if (query.Count == 1)
                {
                    res = ShiftsTypes.Afternoon;
                }

            }
            return res;
        }
```

The next that I do is call to the most important method in that application (getRandomEngineer). This method will apply the 3 busines rules deleting from the engineers list all the engineers that not accomplish this 3 rules.

```c#
     /// <summary>
        /// Get a random engineer that accomplish stablished rules
        /// </summary>
        /// <param name="date"></param>
        /// <returns></returns>
        public Models.Engineer getRandomEngineer(DateTime date)
        {
            Models.Engineer res = null;
            BAU.Data.Engineers contextEngineers = new BAU.Data.Engineers();
            BAU.Data.Calendar contextCalendar = new BAU.Data.Calendar();
            Calendar cal = new Calendar();

            //We get all engineers.
            List<Models.Engineer> listAll = getAll();

            //We get all engineers that we have to remove becouse of the rules.
            List<Models.Engineer> listUsedByDay = contextCalendar.getUsedByDay(date); //Rule 1 "An engineer can do at most one half day shift in a day."
            List<Models.Engineer> listUsedByDayBefore = contextCalendar.getUsedByDay(date.AddDays(-1)); //Rule 2 "An engineer cannot have half day shifts on consecutive days."
            List<Models.Engineer> listUsedCompleteDayTwoWeeksBefore = cal.getUsedCompleteDayTwoWeeksBefore(date); //Rule 3 "Each engineer should have completed one whole day of support in any 2 week period."

            //We remove rule 1
            if ((listAll.Count > 1) && (listUsedByDay.Count > 0))
            {
                foreach (Models.Engineer ele in listUsedByDay)
                {
                    if ((from tab in listAll where tab.Id == ele.Id select tab).Count() > 0)
                        listAll.Remove(listAll.Single(x => x.Id == ele.Id));
                }
            }

            //We remove rule 2
            if ((listAll.Count > 3) && (listUsedByDayBefore.Count > 0) )
            {
                foreach (Models.Engineer ele in listUsedByDayBefore)
                {
                    if ((from tab in listAll where tab.Id == ele.Id select tab).Count() > 0)
                        listAll.Remove(listAll.Single(x => x.Id == ele.Id));
                }
            }

            //We remove rule 3
            if ( (listUsedCompleteDayTwoWeeksBefore.Count > 0) && (listUsedCompleteDayTwoWeeksBefore != listAll) )
            {
                foreach (Models.Engineer ele in listUsedCompleteDayTwoWeeksBefore)
                {
                    if ((from tab in listAll where tab.Id == ele.Id select tab).Count() > 0)
                        listAll.Remove(listAll.Single(x => x.Id == ele.Id));
                }
            }

            //Get random
            if (listAll.Count > 0)
            {
                Random rnd = new Random();
                int num = rnd.Next(listAll.Count);
                res = listAll[num];
            }

            return res;
        }

    }
```

**Complete method code**

```c#
        /// <summary>
        /// Insert in Database a random engineer in the free shift
        /// </summary>
        /// <param name="date"></param>
        /// <returns></returns>
        public int InsertRandomEngineer()
        {
            int res = 0;
            int idCalendar = 0;
            Engineers contextEngineers = new Engineers();
            Models.Calendar calendar = null;

            DateTime firstFreeDate = getFirstFreeDate();
            int currentShift = (int)getFreeShiftDay(firstFreeDate); //Get free shift in specified date
            if (currentShift > 0)
            {
                Models.Engineer engineerSelected = contextEngineers.getRandomEngineer(firstFreeDate);
                calendar = new Models.Calendar(firstFreeDate, engineerSelected, currentShift);
            }
            idCalendar = Insert(calendar);

            if (idCalendar > 0)
            {
                //We find the position of the selecte engineer in the list (For Selection Wheel Client)
                List<Models.Engineer> listEngineers = contextEngineers.getAll();
                foreach (Models.Engineer ele in listEngineers)
                {
                    if (ele.Id == calendar.EngineerAssigned.Id)
                        return (res+1);
                    res++;
                }
            }

            return res;
        }
```