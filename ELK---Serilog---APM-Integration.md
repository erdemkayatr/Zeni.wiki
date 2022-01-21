Requirements;

## **Step 1.** 

You must have in your computer docker which has been working. If you haven't; please download and install this [Docker Link](https://docs.docker.com/desktop/)

## **Step 2.** 

Firstly; you must got to "docker-compose-elk-apm.yml" directory. After, you open a powershell window in there. Then, execute this command;

` docker-compose -f docker-compose-elk-apm.yml up -d`

**If you have given this error;**

` - Network elk_zeni_blog_network  Error                                                                          
failed to create network elk_zeni_blog_network: Error response from daemon: plugin "zeni_blog_bridge" not found`

You must execute this command in powershell that you have opened in "docker-compose-elk-apm.yml" directory;

`docker network create zeni_blog_network`

Then, execute again this command;

` docker-compose -f docker-compose-elk-apm.yml up -d`

## **Step 3.**

Check your Elastich Urls

http://localhost:9200 ==>ElastichSeach Url
http://localhost:5601 ==> Kibana Url
http://localhost:8200 ==> APM Url

## **Step 4.**

You must install these nuget packages;

`Elastic.Apm.AspNetCore`

`Serilog`

`Serilog.AspNetCore`

`Serilog.Formatting.Elasticsearch`

`Serilog.Settings.AppSettings`

`Serilog.Settings.Configuration`

`Serilog.Sinks.Elasticsearch`

`Serilog.Enrichers.Environment`

## **Step 5.**

Add these codes in your Program.cs. You can see examples in Zeni.Services.* project's Program.cs

`builder.Host.UseSerilog((ctx, lc) => lc.WriteTo.Elasticsearch(new ElasticsearchSinkOptions(
        new Uri("http://localhost:9200/"))
{
    AutoRegisterTemplate = true,
    TemplateName = "serilog-events-teamplate",
    IndexFormat = "Zeni.Services.Category-log-{0:yyyy.MM.dd}"
}).ReadFrom.Configuration(ctx.Configuration));`

`app.UseSerilogRequestLogging();`

`app.UseElasticApm(app.Configuration);`


## **Step 6.**

Add these parameters in your appsettings.json file;

`"ElasticApm": {
    "ServerUrl": "http://localhost:8200",
    "LogLevel": "Debug",
    //   "SecretToken": "apm-server-secret-token",
    "TransactionSampleRate": 1.0
  }`


`"Serilog": {
    "WriteTo": [
      {
        "Name": "Elasticsearch",
        "Args": {
          "nodeUris": "http://localhost:9200;",
          "indexFormat": "Zeni.Services.Category-log-{0:yyyy.MM}",
          "batchPostingLimit": 50,
          "batchAction": "Create",
          "period": 2,
          "inlineFields": true,
          "restrictedToMinimumLevel": "Information"
        }
      }
    ]
  }`

