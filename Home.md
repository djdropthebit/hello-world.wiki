Welcome to the hello-world wiki!

using App.config

Add
  <appSettings>
    <add key="DataDirectory" value="D:\Download"/>
  </appSettings>

Add
using System.Configuration;

Form1
  this.dataDirectory = ConfigurationManager.AppSettings["DataDirectory"];

Form2
  this.dataDirectory = ConfigurationManager.AppSettings["DataDirectory"];