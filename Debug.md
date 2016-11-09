## StopWatcher
    public class InvokeContext : IDisposable
    {
        private Stopwatch _stopWatch;
        private string _name;

        public static InvokeContext StartNew(string name)
        {
            return new InvokeContext(name);
        }

        public InvokeContext(string name)
        {
            _stopWatch = Stopwatch.StartNew();
            _name = name;
        }

        public void Dispose()
        {
            _stopWatch.Stop();
            TimeSpan ts = _stopWatch.Elapsed;
            string elapsedTime = String.Format("{0:00}:{1:00}:{2:00}.{3:000}",
                ts.Hours, ts.Minutes, ts.Seconds,
                ts.Milliseconds);
            
            Console.WriteLine("[{0}]:{1}", _name, elapsedTime);
        }
    }