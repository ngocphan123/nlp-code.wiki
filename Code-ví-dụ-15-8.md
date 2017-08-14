> using System;<br/>
> using System.Collections.Concurrent;<br/>
> using System.Collections.Generic;<br/>
> using System.IO;<br/>
> using System.Threading.Tasks;<br/>
> using System.Threading;<br/>
> namespace TestTask<br/>
> {
>     class Program<br/>
>     {<br/>
>         static void Main(string[] args)<br/>
>         {<br/>
>            /*Tạo nhiều task bằng mảng<br/>
>             * 
>             * var tasks = new Task[3];<br/>
>             var rnd = new Random();<br/>
>             for (int ctr = 0; ctr <= 2; ctr++)<br/>
>                 tasks[ctr] = Task.Run(() => Thread.Sleep(rnd.Next(500, 3000)));<br/>
>             try
>             {
>                 int index = Task.WaitAny(tasks);
>                 Console.WriteLine("Task #{0} completed first.\n", tasks[index].Id);
>                
>                 Console.WriteLine("Status of all tasks:");
>                 foreach (var t in tasks)
>                 {                   
>                     Console.WriteLine("   Task #{0}: {1}", t.Id, t.Status);
>                 }
>                 Console.WriteLine("Task #{0} completed first.\n", tasks[index].Id);

>                 Console.WriteLine("Status of all tasks:");
>                 foreach (var t in tasks)
>                 {
>                     Console.WriteLine("   Task #{0}: {1}", t.Id, t.Status);
>                 }
>                    
>             }
>             catch (AggregateException)
>             {
>                 Console.WriteLine("An exception occurred.");
>             }*/

>             /*Tạo nhiều task bằng list*/            
>             var tasks = new List<Task>();

>             List<Test> khoitao = new List<Test>();
>             khoitao.Add(new Test("ngọc", 1));
>             khoitao.Add(new Test("ngọc", 1));
>             khoitao.Add(new Test("ngọc", 1));
>             foreach (Test k in khoitao)
>             {
>                 Task<Test> t = Task<Test>.Factory.StartNew(() => actionTask(k));
>                 tasks.Add(t);
>             } 
>           
>             /* //Lấy chỉ số  của tasks chạy xong đầu tiên
>                   int index = Task.WaitAny(tasks.ToArray());
>            
>                  Console.WriteLine("Task #{0} completed first.\n", tasks[index].Id);
>                  Console.WriteLine("Status of all tasks:");
>                  foreach (var t in tasks)
>                  {
>                      Console.WriteLine("   Task #{0}: {1}", t.Id, t.Status);
>                  }
>                  List<int> status = new List<int>();
>                  foreach (var t in tasks)
>                  {              
>                      if (t.IsCompleted)
>                      {
>                          status.Add(t.Id);
>                      }
>                      if (status.Count == 2)
>                      {
>                          //int tong = tasks[index]
>                      }
>                  }

>                  //xóa các  tasks chạy xong
>                  tasks.RemoveAll(x => x.IsCompleted);*/
>             Dictionary<string, int> Vocabulary = new Dictionary<string, int>();
>             Dictionary<string, TuDien> OjVocabulary = new Dictionary<string, TuDien>();
>             Task.WaitAll(tasks.ToArray());
>             foreach (Task<Test> t in tasks)
>             {
>                 /* int value = 1;
>                  if (Vocabulary.TryGetValue(t.Result.Name, out value))
>                  {
>                      Vocabulary[t.Result.Name] += 1;                    
>                  }
>                  else
>                  {
>                      Vocabulary.Add(t.Result.Name, 1);
>                  }    */
>                 TuDien Ojvalue = new TuDien("","",0);
>                 if (OjVocabulary.TryGetValue(t.Result.Name, out Ojvalue))
>                 {
>                     Ojvalue.Count += 1;
>                     OjVocabulary[t.Result.Name] = Ojvalue;
>                 }
>                 else
>                 {
>                     OjVocabulary.Add(t.Result.Name, new TuDien(t.Result.Name, "N", 1));
>                 }
>         

>                 
>                 Console.WriteLine("   Task #{0}: {1}; value: {2} ", t.Id, t.Status, t.Result.Name);
>             }

>         }
>         static Test actionTask(Test ctr)
>         {
>             // Just loop.

>             //number.Add(ctr);
>             return ctr;
>             
>         }
>         class Test
>         {

>             public string Name { get; set; }
>             public int so { get; set; }
>             public Test(string n1, int s1)
>             {
>                 Name = n1;
>                 so = s1;
>             }

>         }

>         class TuDien
>         {

>             public string Word { get; set; }
>             public string TypeWord { get; set; }
>             public int Count { get; set; }
>             public TuDien(string n1, string typeword, int s1)
>             {
>                 Word = n1;
>                 TypeWord = typeword;
>                 Count = s1;
>             }

>         }
>         
>     }
> }
