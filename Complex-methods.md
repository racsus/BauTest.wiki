The more complex method in that application is the method por assign a new engineer to the calendar and accomplish the 3 business rules requireds. I attach here the code and I am going to comment the code.

The first that I have in the method is looking for the first free date, that is becouse user don't select the date, the system will have to find the first free date after current date.

```c#
DateTime firstFreeDate = getFirstFreeDate();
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