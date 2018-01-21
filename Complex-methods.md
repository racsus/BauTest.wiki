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