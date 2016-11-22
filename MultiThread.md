# IO
    using (SemaphoreSlim slim = new SemaphoreSlim(0, 30))
    {
        Task[] tasks = new Task[30];
        tasks = tasks.Select(_ => Task.Run(async () =>
        {
            slim.Wait(); 
            await Task.Delay(TimeSpan.FromSeconds(1));
        })).ToArray();

        slim.Release(30);
        Task.WaitAll(tasks);
    }}

# Compute
    Parallel.For(1, 30, new ParallelOptions() {MaxDegreeOfParallelism = 30}, (_) => Task.Delay(TimeSpan.FromSeconds(1)).Wait());