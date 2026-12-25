<div align="center">
  <a href="https://github.com/ClinicalSuppression/crispy-bills">
    <img src="images/logo.png" alt="Logo" width="80" height="80">
  </a>

<h3 align="center">Crispy_Bills</h3>

  <p align="center">
    A local-first bill manager with a Windows desktop app and companion mobile apps.
    <br />
    <a href="https://github.com/ClinicalSuppression/crispy-bills"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="https://github.com/ClinicalSuppression/crispy-bills/issues">Report Bug</a>
    ·
    <a href="https://github.com/ClinicalSuppression/crispy-bills/issues">Request Feature</a>
  </p>
</div>

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![project_license][license-shield]][license-url]

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

## About The Project

I built Crispy_Bills as a local-first bill manager. It helps me track monthly bills, recurring entries, and yearly planning with SQLite-backed data.

My repo includes:

- Desktop app: .NET 8 WPF (`CrispyBills.csproj`)
- Mobile app: .NET MAUI (`CrispyBills.Mobile.Android`; Android is the primary documented target, and the project also lists iOS, Mac Catalyst, and Windows when building on Windows)
- Parity tests and utility scripts for validation and regression
- Local release automation for build, release artifact generation, and GitHub publish

Features I list for it:

- Year/month bill tracking with inline edits
- Undo/redo, light/dark theme, and grid editing options such as font size (desktop)
- Monthly income alongside bills (desktop and mobile)
- Recurring bill propagation into future months
- Paid/unpaid/past-due status workflows
- Category summary and pie-chart support
- Global notes (desktop panel and mobile Notes flow; included in structured CSV import/export when present)
- CSV import/export and verification tooling
- Mobile: search and category filters, bill templates, year archive, export, and optional diagnostics logging

By default, my user data is under `%USERPROFILE%\Documents\CrispyBills`. That includes yearly databases, the notes database, backups, and test artifacts.

### Built With

* [![C#][CSharp-shield]][CSharp-url]
* [![.NET][NET-shield]][NET-url]
* [![SQLite][SQLite-shield]][SQLite-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Getting Started

### Prerequisites

* Windows (desktop app and typical Android dev/publish workflow)
* .NET SDK 8 or newer for the WPF project (`net8.0-windows` in `CrispyBills.csproj`)
* .NET SDK 9 with the .NET MAUI workload for the mobile project (`net9.0-android` and other targets in `CrispyBills.Mobile.Android.csproj`; install with `dotnet workload install maui` if needed)
* For Android build/publish: OpenJDK under `%LOCALAPPDATA%\Programs\OpenJDK`, Android SDK under `%LOCALAPPDATA%\Android\Sdk`, and Android application ID `com.crispybills.mobile.android`
* For the publish-to-GitHub flow: Git, and GitHub CLI (`gh`) authenticated with `repo` scope

### Installation

Terminal / CLI (source). I clone the repo and build the desktop app from source:

```powershell
git clone https://github.com/ClinicalSuppression/crispy-bills.git
cd crispy-bills
dotnet build CrispyBills.sln
Start-Process -FilePath "bin\Debug\net8.0-windows\CrispyBills.exe" -WorkingDirectory "$PWD"
```

Windows installer: download the latest installer (`crispybills-vX.Y.Z-win-x64.exe`) from the [Releases](https://github.com/ClinicalSuppression/crispy-bills/releases) page and run it.

Android: download the latest APK (`crispybills-vX.Y.Z-android.apk`) from the [Releases](https://github.com/ClinicalSuppression/crispy-bills/releases) page and install it on my Android device.

The MAUI project is not included in `CrispyBills.sln`. I build it on its own:

```powershell
$jdkPath=(Get-ChildItem (Join-Path $env:LOCALAPPDATA 'Programs\OpenJDK') -Directory | Sort-Object Name -Descending | Select-Object -First 1).FullName
$sdkPath=Join-Path $env:LOCALAPPDATA 'Android\Sdk'
dotnet build '.\CrispyBills.Mobile.Android\CrispyBills.Mobile.Android.csproj' -f net9.0-android -c Release -p:JavaSdkDirectory="$jdkPath" -p:AndroidSdkDirectory="$sdkPath"
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Usage

I build the solution (WPF app and `CrispyBills.Mobile.ParityTests` only; the MAUI project is not in the solution file) and run the desktop app from the Debug output:

```powershell
dotnet build CrispyBills.sln
Start-Process -FilePath "bin\Debug\net8.0-windows\CrispyBills.exe" -WorkingDirectory "$PWD"
```

I run the full regression script with:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "tools\test_all_functions.ps1"
```

I now use [Release Build (Windows + Android)](https://github.com/ClinicalSuppression/crispy-bills/actions/workflows/release-build.yml) to build versioned downloads directly for GitHub Releases. I select an existing tag, choose Windows, Android, or both, and use `verify-only` first. For distribution I choose `draft` or `publish`. The workflow never uploads temporary Actions artifacts or replaces existing assets; Android releases require configured signing secrets.\n\nMy older local release wizard is still available at `tools/release/wizard.ps1`. A typical dry run, from the repository root:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File ".\tools\release\wizard.ps1" -DryRun
```

Guides I keep in the repo: `docs/TESTING.md`, `docs/RELEASE_AUTOMATION_PLAN.md`, `docs/ANDROID_SIGNING.md`, and `docs/PLAY_UPLOAD.md`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Roadmap

I have not published a roadmap for this project in this repo.

See the [open issues](https://github.com/ClinicalSuppression/crispy-bills/issues) for a full list of proposed features (and known issues).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contributing

Contributions are what make the open source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

If you have a suggestion that would make this better, please fork the repo and create a pull request. You can also simply open an issue with the tag "enhancement".
Don't forget to give the project a star! Thanks again!

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## License

Distributed under the PolyForm Noncommercial License 1.0.0. See `LICENSE` for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contact

Chris Miller - chrispm84@gmail.com

Project Link: [https://github.com/ClinicalSuppression/crispy-bills](https://github.com/ClinicalSuppression/crispy-bills)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Acknowledgments

* [Best-README-Template](https://github.com/othneildrew/Best-README-Template)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

[contributors-shield]: https://img.shields.io/github/contributors/ClinicalSuppression/crispy-bills.svg?style=for-the-badge
[contributors-url]: https://github.com/ClinicalSuppression/crispy-bills/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/ClinicalSuppression/crispy-bills.svg?style=for-the-badge
[forks-url]: https://github.com/ClinicalSuppression/crispy-bills/network/members
[stars-shield]: https://img.shields.io/github/stars/ClinicalSuppression/crispy-bills.svg?style=for-the-badge
[stars-url]: https://github.com/ClinicalSuppression/crispy-bills/stargazers
[issues-shield]: https://img.shields.io/github/issues/ClinicalSuppression/crispy-bills.svg?style=for-the-badge
[issues-url]: https://github.com/ClinicalSuppression/crispy-bills/issues
[license-shield]: https://img.shields.io/github/license/ClinicalSuppression/crispy-bills.svg?style=for-the-badge
[license-url]: https://github.com/ClinicalSuppression/crispy-bills/blob/main/LICENSE
[CSharp-shield]: https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white
[CSharp-url]: https://learn.microsoft.com/dotnet/csharp/
[NET-shield]: https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white
[NET-url]: https://dotnet.microsoft.com/
[SQLite-shield]: https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white
[SQLite-url]: https://www.sqlite.org/
