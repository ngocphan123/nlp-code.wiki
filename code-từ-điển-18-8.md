> using System;
> using System.Collections.Generic;
> using System.Linq;
> using System.Web;
> using System.Web.Mvc;
> using edu.stanford.nlp.ling;
> using edu.stanford.nlp.tagger.maxent;
> using Console = System.Console;
> using java.util;
> using java.io;
> using StudyDoIT.Models.NLP;
> using StudyDoIT.Models.Common;
> using System.Data.Entity;
> using System.Text.RegularExpressions;
> using System.Threading.Tasks;
> using System.Threading;

> namespace StudyDoIT.Areas.AdminIT.Controllers
> {
>     public class TaskController : Controller
>     {
>         lCMSData db = new lCMSData();
>         // GET: AdminIT/Task
>         public ActionResult Index()
>         {
>             string urlRoot = System.IO.Path.Combine(Server.MapPath("~/Uploads/english-left3words"), "english-left3words-distsim.tagger");
>             MaxentTagger tagger = new MaxentTagger(urlRoot);
>             var dataGC = db.GroupComents.Where(e => e.ProductId == "170319111826335").ToList();
>             var tasks = new List<Task>();
>             foreach (var group in dataGC)
>             {
>                 Object data = db.Sentenses.Where(e => e.Comment.GroupCommentId == group.Id).ToList();
>                 Task<Dictionary<string, TuDien>> t = Task<Dictionary<string, TuDien>>.Factory.StartNew(() => TaskVocabulary(data, tagger, group.Id));
>                 tasks.Add(t);
>             }
>             Task.WaitAll(tasks.ToArray());
>             foreach (Task<Dictionary<string, TuDien>> t in tasks)
>             {
>                 Dictionary<string, TuDien> Vt = t.Result;
>             }
>             return View();
>         }

>         public class TuDien
>         {
>             public string Id { get; set; }
>             public string Word { get; set; }
>             public string TypeWord { get; set; }
>             public string GroupCommentId { get; set; }
>             public int Count { get; set; }

>             public int Type { get; set; }
>             public TuDien(string id, string n1, string typeword, int s1, string groupommentid, int type)
>             {
>                 Id = id;
>                 Word = n1;
>                 TypeWord = typeword;
>                 GroupCommentId = groupommentid;
>                 Count = s1;
>                 Type = type;
>             }

>         }

>         public class ListTuDien
>         {
>             Dictionary<string, TuDien> Vocabulary;
>             public ListTuDien(Dictionary<string, TuDien> V)
>             {
>                 Vocabulary = V;
>             }

>         }
>         public int Testdb(Object data)
>         {
>             var str = "";
>             return 1;
>         }
>         public Dictionary<string, TuDien> TaskVocabulary(Object data, MaxentTagger tagger, string gr)
>         {
>           Dictionary<string, TuDien> OjVocabulary = new Dictionary<string, TuDien>();
>           foreach (var item in (dynamic)data)
>             {
>                 var text = item.ContentReview;
>                 //string text = "But a lot. ";
>                 var sentences = MaxentTagger.tokenizeText(new StringReader(text)).toArray();
>                 foreach (ArrayList sentence in sentences)
>                 {
>                     try
>                     {
>                         var taggedSentence = tagger.tagSentence(sentence);
>                         string[] str1 = taggedSentence.ToString().Split(',', '[', ']');
>                         #region Tách không tạo từ ghép
>                         foreach (var item2 in str1)
>                         {
>                             try
>                             {
>                                 if (item2.Trim() != "")
>                                 {
>                                     string[] str2 = item2.ToString().Split('/');
>                                     if (str2[1].Trim() == "JJ" || str2[1].Trim() == "JJR" || str2[1].Trim() == "JJS"
>                                         || str2[1].Trim() == "RB" || str2[1].Trim() == "RBR" || str2[1].Trim() == "RBS"
>                                         || str2[1].Trim() == "VBZ" || str2[1].Trim() == "VBD" || str2[1].Trim() == "VBN"
>                                         || str2[1].Trim() == "VBG" || str2[1].Trim() == "VB" || str2[1].Trim() == "VBP"
>                                         || str2[1].Trim() == "NNP" || str2[1].Trim() == "NNS" || str2[1].Trim() == "NN" || str2[1].Trim() == "NNPS")
>                                     {
>                                         string str3 = str2[0].Trim().ToLower();

>                                         //cập nhật từ điển
>                                         if (str2[0].Trim().Count() > 1)
>                                         {
>                                             //string id, string n1, string typeword, int s1, string groupommentid, int type
>                                             TuDien Ojvalue = new TuDien("", "", "", 0, "", 0);
>                                             string idv = Public.GetID();
>                                             if (OjVocabulary.TryGetValue(str2[1].Trim() + "_" + str3, out Ojvalue))
>                                             {
>                                                 Ojvalue.Count += 1;
>                                                 OjVocabulary[str2[1].Trim() + "_" + str3] = Ojvalue;
>                                             }
>                                             else
>                                             {
>                                                 OjVocabulary.Add(str2[1].Trim() + "_" + str3, new TuDien(idv, str3, str2[1].Trim(), 1, gr, 1));
>                                             }
>                                         }
>                                     }
>                                 }
>                             }
>                             catch { }
>                         }
>                         #endregion
>                     }
>                     catch { }
>                 }
>             }

>             ListTuDien V = new ListTuDien(OjVocabulary);
>             return OjVocabulary;
>         }
>     }
> }