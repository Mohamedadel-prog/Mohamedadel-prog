<img src="./cover-graphite.svg" width="100%" alt="Mohamed Adel, .NET backend developer from Mansoura, Egypt. A git graph shows my branch merging into pgexporter on 5 October, curl on 29 November and Quartz.NET on 21 December 2026.">

I build web APIs with C# and ASP.NET Core, and I fix bugs in the open-source tools developers already use. I'm in my final year of Computer Science at Mansoura University and graduate in 2027.

<p>
  <a href="https://mohamed-adel-dotnet.vercel.app/"><img height="32" alt="Portfolio" src="https://img.shields.io/badge/Portfolio-1F6FCB?style=for-the-badge"></a>
  <a href="https://www.linkedin.com/in/mohamed-adel08/"><img height="32" alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-38414C?style=for-the-badge"></a>
  <a href="mailto:mmomoadel@gmail.com"><img height="32" alt="Email" src="https://img.shields.io/badge/Email-38414C?style=for-the-badge"></a>
  <a href="https://wa.me/201225167636"><img height="32" alt="WhatsApp" src="https://img.shields.io/badge/WhatsApp-38414C?style=for-the-badge"></a>
</p>

## Open source

| Project | What I fixed | Status |
| :-- | :-- | :-- |
| **[curl](https://github.com/curl/curl)**<br><img alt="curl stars" src="https://img.shields.io/github/stars/curl/curl?style=flat&label=stars&color=1F6FCB"> | Copying a curl handle could store the same host twice in its HSTS cache, the list of sites that must use HTTPS. Matching entries are now merged, keeping the stricter rule. | [Merged](https://github.com/curl/curl/pull/24186), released in 8.24.0 |
| **[Quartz.NET](https://github.com/quartznet/quartznet)**<br><img alt="Quartz.NET stars" src="https://img.shields.io/github/stars/quartznet/quartznet?style=flat&label=stars&color=1F6FCB"> | A database timeout during schema validation was reported as a schema problem. The error now names the timeout, so nobody runs a migration they don't need. | [Merged](https://github.com/quartznet/quartznet/pull/4610), released in 4.10.1 and 3.22.15 |
| **[pgexporter](https://github.com/pgexporter/pgexporter)**<br><img alt="pgexporter stars" src="https://img.shields.io/github/stars/pgexporter/pgexporter?style=flat&label=stars&color=1F6FCB"> | PostgreSQL metrics now follow the standard Prometheus text format, with tests for the HTTP and bridge endpoints. | [Merged](https://github.com/pgexporter/pgexporter/pull/598) |

<details>
<summary><b>See the curl fix</b></summary>

```diff
-      CURLcode result = hsts_create(dst, sts->host, strlen(sts->host),
-                                    sts->includeSubDomains != 0, sts->expires);
+      struct stsentry *existing = hsts_check(dst, sts->host, hlen, FALSE);
+
+      if(existing) {
+        if(sts->expires > existing->expires)
+          existing->expires = sts->expires;
+        if(sts->includeSubDomains)
+          existing->includeSubDomains = TRUE;
+      }
```

If the host is already in the copy, keep the later expiry date and the stricter subdomain rule. [Full change](https://github.com/curl/curl/commit/9fb5891d40231258769d2116bf1360264cf6a0b7)

</details>

<details>
<summary><b>See the Quartz.NET fix</b></summary>

```csharp
internal static bool IsSqlServerCommandTimeout(Exception exception)
{
    for (Exception? candidate = exception; candidate is not null; candidate = candidate.InnerException)
    {
        if (HasErrorNumber(candidate, static number => number == -2))
        {
            return true;
        }
    }

    return false;
}
```

SQL Server reports a command timeout as error -2, sometimes buried inside other exceptions, so this checks the whole chain. [Full change](https://github.com/quartznet/quartznet/pull/4610/files)

</details>

## Projects

<p>
<a href="https://github.com/mohamed-diaa-24/PetroVision"><img src="./card-petrovision.svg" width="410" alt="PetroVision 360: watches refinery cameras for safety violations. My team&#x27;s graduation project. ASP.NET Core, SignalR, SQL Server, React."></a>
<a href="https://github.com/Mohamedadel-prog/FinTrack"><img src="./card-fintrack.svg" width="410" alt="FinTrack: personal finance app for accounts, categories, transactions and transfers. ASP.NET Core MVC, Identity, EF Core."></a>
<a href="https://github.com/Mohamedadel-prog/egyptian-arabic-sentiment-cpu-benchmark"><img src="./card-sentiment.svg" width="410" alt="Egyptian Arabic sentiment: my paper on sentiment models that run on an ordinary CPU. Macro-F1 on the ASTD test set: logistic regression on characters 0.451, SVM on characters 0.443, logistic regression on words 0.423, fastText 0.414, CNN 0.383."></a>
<a href="https://github.com/Mohamedadel-prog/DevDictionary"><img src="./card-devdictionary.svg" width="410" alt="DevDictionary: an API for my own dictionary of coding terms, with examples, tags and favorites. ASP.NET Core, EF Core, JWT."></a>
</p>

## Tools

<p>
<img height="28" alt="C#" src="https://img.shields.io/badge/C%23-38414C?style=for-the-badge">
<img height="28" alt=".NET" src="https://img.shields.io/badge/.NET-38414C?style=for-the-badge&logo=dotnet&logoColor=4DA3FF">
<img height="28" alt="SQL Server" src="https://img.shields.io/badge/SQL%20Server-38414C?style=for-the-badge">
<img height="28" alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-38414C?style=for-the-badge&logo=postgresql&logoColor=4DA3FF">
<img height="28" alt="Docker" src="https://img.shields.io/badge/Docker-38414C?style=for-the-badge&logo=docker&logoColor=4DA3FF">
<img height="28" alt="Flutter" src="https://img.shields.io/badge/Flutter-38414C?style=for-the-badge&logo=flutter&logoColor=4DA3FF">
<img height="28" alt="React" src="https://img.shields.io/badge/React-38414C?style=for-the-badge&logo=react&logoColor=4DA3FF">
<img height="28" alt="Python" src="https://img.shields.io/badge/Python-38414C?style=for-the-badge&logo=python&logoColor=4DA3FF">
<img height="28" alt="Git" src="https://img.shields.io/badge/Git-38414C?style=for-the-badge&logo=git&logoColor=4DA3FF">
</p>
