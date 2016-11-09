## StopWatcher
        private static void InvokeWithStopWatcher(Action action, string id = null)
        {
            Stopwatch stopWatch = new Stopwatch();
            stopWatch.Start();
            action();
            stopWatch.Stop();
            TimeSpan ts = stopWatch.Elapsed;
            string elapsedTime = String.Format("{0:00}:{1:00}:{2:00}.{3:000}",
                ts.Hours, ts.Minutes, ts.Seconds,
                ts.Milliseconds);
            if (!string.IsNullOrEmpty(id))
            {
                Console.WriteLine("id:" + id);
            }
            Console.WriteLine(elapsedTime);
        }