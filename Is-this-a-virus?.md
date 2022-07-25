I assure you it's not, but it will be detected as one.

Downloading as well as running either `disenchanter.exe` or `disenchanter_up.exe` will probably cause a trojan alert from your antivirus. 

## _Why?_

As the script is written in Ruby, it needs Ruby to run. Unless you're a Ruby developer, you probably don't have it installed on your machine. 

The executable contains the means to create a temporary Ruby environment for the duration of the script run so you don't need to install Ruby.

Creating temporary files is an indicator for trojan-like behavior, which is the reason the executable is being detected as potentially malicious.

**Known false positives in Windows Defender**:

- Trojan:Win32/Wacatac.B!ml

- Trojan:Script/Wacatac.B!ml

- Trojan:Win32/Sabsik.FL.B!ml

## _The script got deleted by Windows Defender, what can I do?_

You'll have to [restore the file](https://docs.microsoft.com/en-us/microsoft-365/security/defender-endpoint/restore-quarantined-files-microsoft-defender-antivirus?view=o365-worldwide) from your Windows Defender settings.

If it keeps getting deleted or you keep getting alerts, consider [creating an exclusion](https://support.microsoft.com/en-us/windows/add-an-exclusion-to-windows-security-811816c0-4dfd-af4a-47e4-c301afe13b26).

## _This still seems fishy, are there alternatives?_

You can read the source code on GitHub to make sure the script only does what I claim it does.

Then you can either:

- Run the Ruby script (`disenchanter.rb`) yourself

  - Requires [Ruby](https://www.ruby-lang.org/)

  - Requires bundler (run `gem install bundler`)

  - Run `bundle install` in the source's root folder to install dependencies

- Build the executable yourself – I used [Ocra](https://github.com/larsch/ocra) 1.3.11 with the config provided in [`build.cmd`](https://github.com/marvinscham/disenchanter/blob/main/build.cmd)

  - Requires the same preparation steps as the previous option

Keep in mind that the self-update functionality will still retrieve newly released versions of the pre-built executable from GitHub. This requires your explicit consent, though.