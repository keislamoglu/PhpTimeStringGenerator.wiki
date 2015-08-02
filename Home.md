## Welcome to the PhpTimeStringGenerator wiki!

**Usage examples:**

        $timeString = new TimeStringGenerator();

        /*
         * Print generated raw string
         */
        // Calculate from 'now' if 'from' is not set
        var_dump($timeString->day(20)->get()); // string '+20 days' (length=8)
        var_dump($timeString->from('2014-10-10')->day(10)->future()->get()); // string '2014-10-10 +10 days' (length=19)
        var_dump($timeString->past()->get()); // string '2014-10-10 -10 days' (length=19)

        /*
         * Reset definitions
         */
        $timeString->reset();

        /*
         * Print datetime
         */
        var_dump($timeString->from('1991-10-15 15:40:00')->year(24)->hour(2)->second(20)->future()->getDate()); // string '2015-10-15 17:40:20' (length=19)

        /*
         * Print timestamp
         */
        var_dump($timeString->getTime()); // int 1444920020
