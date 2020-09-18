Welcome to the hello-world wiki!

app.config

  <appSettings>
    <add key="DataDirectory" value="D:\Download"/>
  </appSettings>
using System.Configuration;

this.dataDirectory = ConfigurationManager.AppSettings["DataDirectory"];