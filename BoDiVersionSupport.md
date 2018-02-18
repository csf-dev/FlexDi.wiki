Each FlexDi version supports a specific version of BoDi.  The table below indicates which FlexDi version may be used as a drop-in replacement for which BoDi version.  All version numbers are based upon those released to **NuGet**.

| BoDi version         | FlexDi version  |
| -------------------- | --------------- |
| [BoDi v1.2.0-alpha5] | *no support*    |
| [BoDi v1.2.0]        | *no support*    |
| [BoDi v1.3.0]*       | [FlexDi v1.0.0] |

[BoDi v1.2.0-alpha5]: https://www.nuget.org/packages/BoDi/1.2.0-alpha5
[BoDi v1.2.0]: https://www.nuget.org/packages/BoDi/1.2.0
[BoDi v1.3.0]: https://www.nuget.org/packages/BoDi/1.3.0

[FlexDi v1.0.0]: https://www.nuget.org/packages/CSF.FlexDi/1.0.0

## Notes
\* BoDi **v1.3.0** (at the time of writing) is *not tagged in its github repository*.  It is presumed that the code released on NuGet as version 1.3.0 corresponds to [commit 599d7f](https://github.com/gasparnagy/BoDi/commit/599d7fef80b5049e9009360520b821223bca3887). This presumption is based upon the author date of the commit versus the publish date of the NuGet package.