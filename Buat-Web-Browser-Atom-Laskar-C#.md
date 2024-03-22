1. Buat Form
`dotnet new winforms`

![image](https://github.com/habibmarzuqi/c-/assets/23160852/4bdd9e21-80a4-4ab2-865a-7f949282879b)

2. install chefsharp > https://www.nuget.org/packages/CefSharp.WinForms/
dotnet add package CefSharp.WinForms --version 122.1.120

![image](https://github.com/habibmarzuqi/c-/assets/23160852/c8b252a4-2015-4188-bb44-2ed7dfa3bba4)

3. 

`PS C:\Users\user\atomDesktop> dotnet new winforms

//running aplikasi
dotnet run

protected override void OnLoad(EventArgs e)
        {
            base.OnLoad(e);
            this.FormBorderStyle = FormBorderStyle.None; // Hide the form border and title bar
            this.TopMost = false; // Make the form always on top
            //this.Bounds = Screen.PrimaryScreen.Bounds; // Make the form full screen
        }
		
		
//publish
dotnet publish -c Release -r win-x64 --self-contained true

//Form1.cs
// Form1.cs
using System;
using System.Windows.Forms;
using CefSharp;
using CefSharp.WinForms;

namespace atomDesktop
{
    public partial class Form1 : Form
    {
        private ChromiumWebBrowser chromeBrowser;

        public Form1()
        {
            InitializeComponent();
            InitializeChromium();
        }

        private void InitializeChromium()
        {
            var settings = new CefSettings();
            // Set some options here if needed
            settings.CefCommandLineArgs.Add("ignore-certificate-errors", "1"); // This will ignore all certificate errors

            Cef.Initialize(settings);
            chromeBrowser = new ChromiumWebBrowser("https://172.30.30.136/index.php/");
            Controls.Add(chromeBrowser);
            chromeBrowser.Dock = DockStyle.Fill;
        }

       protected override void OnLoad(EventArgs e)
        {
            base.OnLoad(e);
            this.FormBorderStyle = FormBorderStyle.None; // Hide the form border and title bar
            this.TopMost = false; // Make the form always on top
            this.Bounds = Screen.PrimaryScreen.Bounds; // Make the form full screen
            this.WindowState = FormWindowState.Maximized; // Ensure the window is maximized
        }

        private void InitializeComponent()
        {
            // Initialization code for your components
        }
    }
}


Form1.Designer.cs
namespace atomDesktop;

partial class Form1
    {
        /// Required designer variable.
        private System.ComponentModel.IContainer components = null;

        /// Clean up any resources being used.
        /// <param name="disposing">true if managed resources should be disposed; otherwise, false.</param>
        protected override void Dispose(bool disposing)
        {
            if (disposing && (components != null))
            {
                components.Dispose();
            }
            base.Dispose(disposing);
        }

        #region Windows Form Designer generated code

        /// Required method for Designer support - do not modify
        /// the contents of this method with the code editor.
        private void InitializeComponent()
        {
            this.webBrowser = new System.Windows.Forms.WebBrowser();
            this.SuspendLayout();
            // 
            // webBrowser
            // 
            this.webBrowser.Dock = System.Windows.Forms.DockStyle.Fill;
            this.webBrowser.Location = new System.Drawing.Point(0, 0);
            this.webBrowser.MinimumSize = new System.Drawing.Size(20, 20);
            this.webBrowser.Name = "webBrowser";
            this.webBrowser.Size = new System.Drawing.Size(800, 450);
            this.webBrowser.TabIndex = 0;
            this.webBrowser.IsWebBrowserContextMenuEnabled = false; // Disable the context menu (right-click)
            this.webBrowser.DocumentCompleted += new System.Windows.Forms.WebBrowserDocumentCompletedEventHandler(this.webBrowser_DocumentCompleted);
            // 
            // Form1
            // 
            this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 13F);
            this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
            this.ClientSize = new System.Drawing.Size(800, 450);
            this.Controls.Add(this.webBrowser);
            this.Name = "Form1";
            this.Text = "Browser";
            this.ResumeLayout(false);

        }

        #endregion

        private System.Windows.Forms.WebBrowser webBrowser;
    }

//atoomDesktop.csrj
<Project Sdk="Microsoft.NET.Sdk.WindowsDesktop">

  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net48</TargetFramework>
    <UseWPF>false</UseWPF>
    <UseWindowsForms>true</UseWindowsForms>
    <LangVersion>latest</LangVersion>
    <EnableDefaultCompileItems>false</EnableDefaultCompileItems>
    <PlatformTarget>x64</PlatformTarget>

  </PropertyGroup>

<ItemGroup>
    <PackageReference Include="CefSharp.WinForms" Version="122.1.120" />
  </ItemGroup>

<ItemGroup>
  <Reference Include="System.Windows.Forms" />
</ItemGroup>
<ItemGroup>
   <Compile Include="Program.cs" />
    <Compile Include="Form1.cs" />
</ItemGroup>


</Project>

//program.cs
// Program.cs
using System;
using System.Windows.Forms;

namespace atomDesktop
{
    static class Program
    {
        [STAThread]
        static void Main()
        {
            Application.EnableVisualStyles();
            Application.SetCompatibleTextRenderingDefault(false);
            
            // Add any CefSharp initialization code if needed before running the form
            
            Application.Run(new Form1());
        }
    }
}
`

![image](https://github.com/habibmarzuqi/c-/assets/23160852/aea93154-12c6-4bff-b58b-d75e25500102)

debug

![image](https://github.com/habibmarzuqi/c-/assets/23160852/cd56beba-5884-4e8a-b9e6-f33d66984f0e)

`dotnet publish -c Release -r win-x64 --self-contained true`