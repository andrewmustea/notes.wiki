# Ubuntu Install

---

**Note**: You may need to enable BIOS virtualization on your device first. This requires you to boot into UEFI and turn on the virtualization setting from there.

1. Load a powershell prompt as an administrator and run the following commands to enable WSL:

    - If you don't have BIOS virtualization enabled, this step will fail.

    ```powershell
    Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All
    Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
    ```

2. Restart your system and run the following commands to install Ubuntu-20.04:

    ```powershell
    wsl --update
    wsl --set-default-version 2
    wsl --install -d Ubuntu-20.04
    ```

3. Wait for WSL to finish installing and enter your desired username and password.

    - If you experience problems with installing or setting up Ubuntu-20.04, try Ubuntu-18.04 instead.

## Moving the WSL Virtual Disk

---

By default, WSL will install Ubuntu in your AppData directory located at:

```
C:\Users\<username>\AppData\Local\Packages\CanonicalGroupLimitedUbuntu[version-number]\LocalState\
```

It's recommended to move the image to a separate drive other than `C:\`, or if a separate drive isn't available, move it to a better location such as `C:\wsl\`.

Be careful where you place your virtual drive, there have been cases of file system errors if your Ubuntu install and yocto are on separate drives.

### Moving the Disk

1. Get the name of your distribution in powershell by running:

    ```powershell
    wsl -l -v
    ```

    You should see something like this:

    ```powershell
    C:\WINDOWS\system32> wsl -l -v
      NAME            STATE           VERSION
    * Ubuntu-20.04    Running         2
    ```

2. Export the distribution to a tar file.

    ```powershell
    wsl --export Ubuntu-20.04 D:\ubuntu.tar
    ```

3. Unregister the current distribution.

    ```powershell
    wsl --unregister Ubuntu-20.04
    ```

4. Import and install the WSL drive in your desired location.

    ```powershell
    wsl --import Ubuntu-20.04 D:\wsl-ubuntu20.04 D:\ubuntu.tar --version 2
    ```

5. Set your default user.

    ```powershell
    ubuntu2004.exe config --default-user <username>
    ```

6. Delete the ubuntu tar.

    ```powershell
    rm D:\ubuntu.tar
    ```

## Optimizing your WSL Virtual Disk

---

Every once in a while, your virtual drive may start to slow down as data gets written to and from the drive extensively. You can fix these kinds of slowdowns by optimizing your drive.

Open powershell as an administrator and run the following:

```powershell
wsl --shutdown
optimize-vhd -path D:\wsl-ubuntu20.04\ext4.vhdx -mode full
```

## Setting Up X11 GUI Support

---

If you have Windows 11, you don't need to worry about setting up X11 as WSL on Windows 11 has X11 built in.

If have Windows 10, it's still possible to enable X11 but it requires setting up your own X11 server.

### Windows 10 X11 GUI Support

1. Download and install [VcXsrv](https://sourceforge.net/projects/vcxsrv/).

    - Be sure to select the `Fonts` option in the installer.

2. Open powershell and run the following commands. This will open up the firewall for X11 forwarding and restrict the new firewall rule to only accept connections from WSL.

    ```powershell
    get-netfirewallrule | where-object -property displayname -eq "VcXsrv windows xserver" | remove-netfirewallrule
    new-netfirewallrule -program "C:\Program Files\VcXsrv\vcxsrv.exe" -displayname "X11" -direction inbound -action allow -protocol tcp -localport 6000 -remoteaddress 172.16.0.0/12,192.168.0.0/12
    ```

3. Run `xauth` to generate credentials for connecting to the X11 server from WSL.

    ```powershell
    new-item -type file -path "${env:USERPROFILE}\.Xauthority"
    & "C:\Program Files\VcXsrv\xauth.exe" add "$((get-netipaddress -addressfamily ipv4 -interfacealias "vEthernet (WSL)").ipaddress):0" . $(wsl mcookie)
    ```

4. Run the following command to verify that you've successfully generated valid credentials.

    ```powershell
    & "C:\Program Files\VcXsrv\xauth.exe" -n list
    ```

    You should get output like this:

    ```powershell
    172.XXX.XXX.1:0 MIT-MAGIC-COOKIE-1 XXXXXXXXXXXXXXXXXX
    ```

5. Create an `x11.xlaunch` file with the commands below.

    ```powershell
    new-item -type file -path "$([Environment]::GetFolderPath("MyDocuments"))\x11.xlaunch" -value @"
    <?xml version="1.0" encoding="UTF-8"?>
    <XLaunch
        WindowMode="MultiWindow"
        ClientMode="NoClient"
        LocalClient="False"
        Display="0"
        LocalProgram="xcalc"
        RemoteProgram="xterm"
        RemotePassword=""
        PrivateKey=""
        RemoteHost=""
        RemoteUser=""
        XDMCPHost=""
        XDMCPBroadcast="False"
        XDMCPIndirect="False"
        Clipboard="True"
        ClipboardPrimary="True"
        ExtraParams="-auth &quot;${env:USERPROFILE}\.Xauthority&quot;"
        Wgl="False"
        DisableAC="False"
        XDMCPTerminate="False"
    />
    "@
    ```

    - You can add Start Menu link to your `xlaunch` in your by creating and moving the shortcut to:

        ```powershell
        C:\Users\<username>\AppData\Roaming\Microsoft\Windows\Start Menu\Programs
        ```

6. Run the x11.xlaunch script. You should see a symbol on your bottom right taskbar with the server information.


7. Run the following commands in WSL to setup x11 credentials:

    ```bash
    echo "xauth -q merge \"\$(wslpath \"\$(powershell.exe -command \"echo \\\${env:USERPROFILE}\" | sed 's/[\\\r]//g')\")/.Xauthority\"" >> ~/.bashrc
    echo -e "DISPLAY=\"\$(ip route show default | sed -n 's/.*via \([^ ]\+\).*$/\1/p'):0\"\nexport DISPLAY" >> tmp/x11.sh
    source ~/.bashrc
    ```

8. Install some X11 apps to test your connection.

    ```bash
    sudo apt install x11-apps
    xclock -update 1
    ```

    You should now see a clock that appears on your Windows desktop.

    - **Note**: You must be running the VcXsrv server anytime you want to use X11 forwarding.

### Enabling Software Rendered Graphics

1. Run the following commands in WSL:

    ```bash
    echo export "LIBGL_ALWAYS_INDIRECT=0" >> ~/.bashrc
    echo export "GALLIUM_DRIVER=llvmpipe" >> ~/.bashrc
    source ~/.bashrc
    ```

2. Install and run `glxgears` to confirm that software rendering is enabled. You should see a new window with a render of moving gears.

    ```bash
    sudo apt install mesa-utils
    glxgears
    ```

### Sharing the Clipboard with WSL

Install `xclip` in WSL to share a clipboard with Windows as long as your X11 connection is active.

```bash
sudo apt install xclip
```

Once installed, you'll be able to copy text onto the Windows clipboard by piping terminal output into `xclip`.

```bash
echo "hello" | xclip
```

### Drawbacks to Windows 10 X11 forwarding

Windows assigns a new virtual network to WSL2 whenever you reboot your Windows machine. This means that WSL uses a new local ip address on reboot and your `.Xauthority` will be invalid.

You'll need to regenerate your `.Xauthority` file in Windows and copy it over to WSL each time you reboot.

One way around this is to save a script to automatically run the X11 setup at bootup.

#### Run X11 Setup on Startup

1. Save the following script as `setupX11.cmd` located in `C:\Users\<username>\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup`.

    ```cmd
    powershell "wsl --exec echo 'WSL Loaded'"
    powershell -command "New-Item -Type File -Path ~\.Xauthority -Force"
    powershell "& \"C:\Program Files\VcXsrv\xauth.exe\" add \"$((Get-NetIPAddress -AddressFamily IPv4 -InterfaceAlias \"vEthernet (WSL)\").IPAddress):0\" . $(wsl mcookie)"
    ```

2. Make sure the following lines are still in your `~/.bashrc`:

    ```bash
    xauth -q merge "$(wslpath "$(powershell.exe -command "echo \${env:USERPROFILE}" | sed 's/[\r]//g')")/.Xauthority"
    DISPLAY="$(ip route show default | sed -n 's/.*via \([^ ]\+\).*$/\1/p'):0"
    export DISPLAY
    ```
