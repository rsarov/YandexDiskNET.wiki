Welcome to the YandexDiskNET samples.
<details>
   <summary>View disk info with select fields</summary>

```c#
using System;
using System.IO;
using YandexDiskNET;

namespace ConAppYandexDiskTest
{
    class Program
    {
        static void Main(string[] args)
        {
            string oauth = "your token";
            YandexDiskRest disk = new YandexDiskRest(oauth);
            DiskInfo diskInfo = disk.GetDiskInfo();

            DiskInfo diskInfoFeilds = disk.GetDiskInfo(new DiskFields[] {
                //DiskFields.Is_paid,
                //DiskFields.Max_file_size,
                //DiskFields.System_folders,
                DiskFields.Total_space,
                ////DiskFields.Trash_size,
                //DiskFields.Unlimited_autoupload_enabled,
                DiskFields.Used_space,
                DiskFields.User
            });
           if(diskInfoFeilds.ErrorResponse.Message == null)            
                Console.WriteLine("User: {0}\nTotal: size {1} bytes\nUsed: {2} bytes", diskInfoFeilds.User.Login, diskInfoFeilds.Total_space, diskInfoFeilds.Used_space);
            else
                Console.WriteLine("No connect to disk");
            Console.Read();            
        }        
    }
}

```
  </details>
<br>
<details>
   <summary>View recources</summary>

```c#
using System;
using System.IO;
using YandexDiskNET;

namespace ConAppYandexDiskTest
{
    class Program
    {
        static void Main(string[] args)
        {
            string oauth = "your token";
            YandexDiskRest disk = new YandexDiskRest(oauth);
            ResInfo resInfoFields = disk.GetResInfo(2000, "your/res", SortField.Size,
                new ResFields[] {
                    //ResFields.Antivirus_status,
                    //ResFields.Created,
                    ResFields.Md5,
                    //ResFields.Media_type,
                    //ResFields.Mime_type,
                    //ResFields.Modified,
                    ResFields.Name,
                    //ResFields.Path,
                    //ResFields.Preview,
                    //ResFields.Public_key,
                    //ResFields.Public_url,
                    ResFields.Sha256,
                    //ResFields.Size,
                    ResFields.Type,
                    ResFields._Embedded
                },
                10, true, "120x240"
                );
            if(resInfoFields.ErrorResponse.Message == null)
            {
                Console.WriteLine("{0} - {1}", resInfoFields.Name, resInfoFields.Type);

                if(resInfoFields._Embedded.Items.Count != 0)
                    foreach (var s in resInfoFields._Embedded.Items)
                        Console.WriteLine("{0} - {1}", s.Name, s.Sha256);              
            }
            else
                Console.WriteLine(resInfoFields.ErrorResponse.Message);

            Console.Read();
        }        
    }
}
```
  </details>
<br>

<details>
   <summary>Download file or folder sync and async console app</summary>

   ```c#
using System;
using System.IO;
using YandexDiskNET;

//Download file or folder sync and async
namespace ConAppYandexDiskTest
{
    class Program
    {
        static void Main(string[] args)
        {
            string oauth = "your token";
            string sourceFileName = "test/test.zip";
            string destFileName = @"E:\downloads\test.zip";

            YandexDiskRest disk = new YandexDiskRest(oauth);

            var err = disk.DownloadResource(sourceFileName, destFileName);
            if(err.Message == null)
                Console.WriteLine("Success downloaded {0}", Path.GetFileName(sourceFileName));
            else
                Console.WriteLine(err.Message);

            destFileName = @"E:\downloads\test1.zip";
            disk.DownloadResourceAcync(sourceFileName, destFileName, SetProgressChange()).Wait();
            if (err.Message == null)
                Console.WriteLine("Success async downloaded {0}", Path.GetFileName(sourceFileName));
            else
                Console.WriteLine(err.Message);

            Console.Read();
        }

        //progress view for console
        public static Progress<double> SetProgressChange()
        {
            Progress<double> progressChange = new Progress<double>();
            progressChange.ProgressChanged += (send, value) => Console.WriteLine((int)value);
            return progressChange;
        }
    }
}
```
  </details>
<br>

<details>
   <summary>Download, upload file sync and async win app</summary>

```c#
using System;
using System.IO;
using System.Windows.Forms;
using YandexDiskNET;

namespace WinFormsYndexDiskTest
{
    public partial class FormMain : Form
    {
        public FormMain()
        {
            InitializeComponent();
        }

        private async void buttonTest_Click(object sender, EventArgs e)
        {
            string oauth = "your token";
            string sourceFileName = "test/test.zip";
            string destFileName = @"E:\downloads\test.zip";

            YandexDiskRest disk = new YandexDiskRest(oauth);

            var err = disk.DownloadResource(sourceFileName, destFileName);
            if (err.Message == null)
                textBox.Text += string.Format("Success downloaded {0}", Path.GetFileName(sourceFileName)) + "\r\n";
            else
                textBox.Text += string.Format(err.Message) + "\r\n";

            err = disk.UploadResource("test3/test16.zip", destFileName, true);
            if (err.Message == null)
                textBox.Text += string.Format("Success uploaded {0}", Path.GetFileName(sourceFileName)) + "\r\n";
            else
                textBox.Text += string.Format(err.Message) + "\r\n";

            err = await disk.DownloadResourceAcync(sourceFileName, destFileName, SetProgressChange());
            if (err.Message == null)
                textBox.Text += string.Format("Success downloaded {0}", Path.GetFileName(sourceFileName)) + "\r\n";
            else
                textBox.Text += string.Format(err.Message) + "\r\n";

            err = await disk.UploadResourceAsync("test3/test17.zip", destFileName, true, SetProgressChange());
            if (err.Message == null)
                textBox.Text += string.Format("Success uploaded {0}", Path.GetFileName(sourceFileName)) + "\r\n";
            else
                textBox.Text += string.Format(err.Message) + "\r\n";
        }

        //progress view for win form
        public Progress<double> SetProgressChange()
        {
            Progress<double> progressChange = new Progress<double>();
            progressChange.ProgressChanged += (send, value) => progressBar.Value = (int)value;
            return progressChange;
        }
    }
}
```
  </details>
<br>
<details>
   <summary>View all files ordered by name</summary>

```c#
using System;
using System.IO;
using YandexDiskNET;

namespace ConAppYandexDiskTest
{
    class Program
    {
        static void Main(string[] args)
        {
            string oauth = "your token";           
            YandexDiskRest disk = new YandexDiskRest(oauth);            
            ResInfo filesByNameFields = disk.GetResourceByName(
                1000000,
                new Media_type[]
                {
                    Media_type.Audio,
                    Media_type.Backup,
                    Media_type.Compressed,
                    Media_type.Book,
                    Media_type.Data,
                    Media_type.Development,
                    Media_type.Diskimage,
                    Media_type.Document,
                    Media_type.Encoded,
                    Media_type.Executable,
                    Media_type.Flash,
                    Media_type.Font,
                    Media_type.Image,
                    Media_type.Settings,
                    Media_type.Spreadsheet,
                    Media_type.Text,
                    Media_type.Unknown,
                    Media_type.Video,
                    Media_type.Web
                },
                SortField.Path,
                new ResFields[] {
                    //ResFields.Antivirus_status,
                    //ResFields.Created,
                    //ResFields.Md5,
                    ResFields.Media_type,
                    //ResFields.Mime_type,
                    //ResFields.Modified,
                    ResFields.Name,
                    ResFields.Path,
                    //ResFields.Preview,
                    //ResFields.Public_key,
                    //ResFields.Public_url,
                    //ResFields.Sha256,
                    //ResFields.Size,
                    //ResFields.Type,
                    ResFields._Embedded
                },
                0, true, "120x240"
                );
            if (filesByNameFields.ErrorResponse.Message == null)
            {
                Console.WriteLine("{0} - {1}", filesByNameFields.Name, filesByNameFields.Type);

                if(filesByNameFields._Embedded.Items.Count != 0)
                    foreach (var s in filesByNameFields._Embedded.Items)
                        Console.WriteLine("{0} - {1} - {2}", s.Name, s.Path, s.Media_type);              
            }
            else
                Console.WriteLine(filesByNameFields.ErrorResponse.Message);

            Console.Read();
        }        
    }
}
```
  </details>
<br>
<details>
   <summary>View all files ordered by date download</summary>

```c#
using System;
using System.IO;
using YandexDiskNET;

namespace ConAppYandexDiskTest
{
    class Program
    {
        static void Main(string[] args)
        {
            string oauth = "your token";           
            YandexDiskRest disk = new YandexDiskRest(oauth);
            ResInfo filesByDateFields = disk.GetResourceByDate(
                (int)5e6,
                new Media_type[]
                {
                    Media_type.Audio,
                    Media_type.Backup,
                    Media_type.Compressed,
                    Media_type.Book,
                    Media_type.Data,
                    Media_type.Development,
                    Media_type.Diskimage,
                    Media_type.Document,
                    Media_type.Encoded,
                    Media_type.Executable,
                    Media_type.Flash,
                    Media_type.Font,
                    Media_type.Image,
                    Media_type.Settings,
                    Media_type.Spreadsheet,
                    Media_type.Text,
                    Media_type.Unknown,
                    Media_type.Video,
                    Media_type.Web
                },
                new ResFields[] {
                    ResFields.Antivirus_status,
                    ResFields.Created,
                    ResFields.Md5,
                    ResFields.Media_type,
                    ResFields.Mime_type,
                    ResFields.Modified,
                    ResFields.Name,
                    ResFields.Path,
                    ResFields.Preview,
                    ResFields.Public_key,
                    ResFields.Public_url,
                    ResFields.Sha256,
                    ResFields.Size,
                    ResFields.Type,
                    ResFields._Embedded
                },
                true, "120x240"
                );
            if (filesByDateFields.ErrorResponse.Message == null)
            {
                Console.WriteLine("{0} - {1}", filesByDateFields.Name, filesByDateFields.Type);

                if(filesByDateFields._Embedded.Items.Count != 0)
                    foreach (var s in filesByDateFields._Embedded.Items)
                        Console.WriteLine("{0} - {1} - {2}", s.Name, s.Path, s.Created);              
            }
            else
                Console.WriteLine(filesByDateFields.ErrorResponse.Message);

            Console.Read();
        }        
    }
}
```
  </details>
<br>
<details>
   <summary>View all files with public url</summary>

```c#
using System;
using System.IO;
using YandexDiskNET;

namespace ConAppYandexDiskTest
{
    class Program
    {
        static void Main(string[] args)
        {
            string oauth = "your token";           
            YandexDiskRest disk = new YandexDiskRest(oauth);
            ResInfo filesByPublicFields = disk.GetResourcePublic(
                500,
                null, //TypeRes.File, 
                new ResFields[] {
                    //ResFields.Antivirus_status,
                    //ResFields.Created,
                    //ResFields.Md5,
                    //ResFields.Media_type,
                    //ResFields.Mime_type,
                    //ResFields.Modified,
                    ResFields.Name,
                    ResFields.Path,
                    //ResFields.Preview,
                    //ResFields.Public_key,
                    ResFields.Public_url,
                    //ResFields.Sha256,
                    //ResFields.Size,
                    //ResFields.Type,
                    ResFields._Embedded
                },
                0, true, "120x240"
                );
            if (filesByPublicFields.ErrorResponse.Message == null)
            {
                Console.WriteLine("{0} - {1}", filesByPublicFields.Name, filesByPublicFields.Public_url);

                if(filesByPublicFields._Embedded.Items.Count != 0)
                    foreach (var s in filesByPublicFields._Embedded.Items)
                        Console.WriteLine("{0} - {1} - {2}", s.Name, s.Path, s.Public_url);              
            }
            else
                Console.WriteLine(filesByPublicFields.ErrorResponse.Message);

            Console.Read();
        }        
    }
}
```
  </details>
<br>
<details>
   <summary>View trash</summary>

```c#
using System;
using System.IO;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace YandexDiskNET
{
    class Program
    {       
        static void Main(string[] args)
        {
            string oauth = "your token";
            YandexDiskRest disk = new YandexDiskRest(oauth);            
            ResInfo recycleInfoFields = disk.GetRecycleInfo((int)1e7, null, SortDeleted.Deleted,
              new ResFields[] {
                    //ResFields.Antivirus_status,
                    //ResFields.Created,
                    //ResFields.Md5,
                    //ResFields.Media_type,
                    //ResFields.Mime_type,
                    //ResFields.Modified,
                    ResFields.Name,
                    ResFields.Path,
                    //ResFields.Preview,
                    //ResFields.Public_key,
                    //ResFields.Public_url,
                    //ResFields.Sha256,
                    //ResFields.Size,
                    //ResFields.Type,
                    ResFields._Embedded
              },
              0, true, "120x240"
              );
            if (recycleInfoFields.ErrorResponse.Error == null)
            {
                if(recycleInfoFields._Embedded.Items.Count != 0)                
                    foreach (var s in recycleInfoFields._Embedded.Items)
                        Console.Out.WriteLine("{0} - {1}", s.Name, s.Path);           
                else
                    Console.Out.WriteLine("Rubbish empty");
            }
            else
                Console.Out.WriteLine(recycleInfoFields.ErrorResponse.Message);            
            Console.Read();
        }
    }
}
```
  </details>
<br>
<details>
   <summary>Create, Delete, Copy, Move, Restore and Public resource</summary>

```c#
using System;
using System.IO;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace YandexDiskNET
{
    class Program
    {       
        static void Main(string[] args)
        {
            string oauth = "your token";
            YandexDiskRest disk = new YandexDiskRest(oauth);
            string folder = "NewFolder";
            string copy = "NewFolder1";
            string move = "NewFolder2";

            var e = disk.DeleteResource(folder, true);
            if (e.Message == null)
                Console.WriteLine("{0} delete successful.", folder);
            else
                Console.WriteLine(e.Message);

            e = disk.CreateFolder(folder);
            if (e.Message == null)
                Console.WriteLine("{0} created successful.", folder);
            else
                Console.WriteLine(e.Message);

            e = disk.CopyResource(folder, copy, true);
            if (e.Message == null)
                Console.WriteLine("{0} - {1} copy successful.", folder, copy);
            else
                Console.WriteLine(e.Message);

            e = disk.MoveResource(folder, move, true);
            if (e.Message == null)
                Console.WriteLine("{0} - {1} move successful.", folder, move);
            else
                Console.WriteLine(e.Message);

            e = disk.DeleteResource(move, true);
            if (e.Message == null)
                Console.WriteLine("{0} delete successful.", move);
            else
                Console.WriteLine(e.Message);

            e = disk.RestoreResource(move, folder, true);
            if (e.Message == null)
                Console.WriteLine("{0} - {1} restore successful.", move, folder);
            else
                Console.WriteLine(e.Message);

            e = disk.PublicResource(folder);
            if (e.Message == null)
                Console.WriteLine("{0} public successful.", folder);
            else
                Console.WriteLine(e.Message);
            Console.Read();
        }
    }
}

```
  </details>
<br>


