*   **Q**: Need I do something else when I extracted OsuRTDP&RTPP?<br> 
    **A**: No,You can start Sync and play, rtpp start to work after Sync starting.

*   **Q**: How to switch langague?<br>
    **A**: Well you have to type `listlang` and check is there language support you want.Then you can type `lang (lang-code)`,such as 
    ```
    lang en-US
    ```
    of
    ```
    lang zh-CN
    ```
    then you type `restart` and it will apply.

*   **Q**:How to make PP displayer GUI-Window elements Color/Transparency?<br>
    **A**: Follow these step:
    * Open config.ini and find section named "`RealTimePPDisplayer.SettingIni`";
    * Set `PPFontColor`/`HitObjectFontColor`/`BackgroundColor` Color you want[Details]().
    * Save and start Sync to check;<br>
    Notice: Value is `ARGB` hex code.

*   **Q**:How to customize?<br>
    **A**:You have learn about [settings of this plugin]() and modify them in config.ini.

*   **Q**:Why I/OBS can't see/update PP GUI-Window displayer when I play osu! fullscreen?<br>
    **A**:Because of OS rendering `execusive mode`,it can't `display/update` when osu! is `fullscreen`
    > * If osu! is fullscreen and you want to see,[here](https://osu.ppy.sh/forum/t/697214) you want.
    > * If osu! is boardless fullscreen and you want to see,please set `Topmost=True` and set `BackgroundColor=00000000`.
    > * If osu! is fullscreen and you want to show it to OBS,please use text-mode or mmf-mode,[Details](https://github.com/KedamaOvO/RealTimePPDisplayer/wiki/How-to-setup-obs-plugins-when-you-are-playing-osu!-fullscrren)

# Troubles

*   **Q**:Whyyyyyyy I fee...eel llaaaaaagggg?<br>
    **A**:Maaaayybe yourrrr cooompputterrr cannt prroceess hvearyyyy caculatioooon.Yoouu hhhave to sseeet `ListenInterval` annnd increease valuuue in sectionnn `OsuRTDataProvider.SettingIni`.
    >   In fact calculating pp with WPF window is heavy work because of pasing beatmap and reading data,
    In our branchmark test:<br> 
    >   (ListenInterval=100 , CPU = i7-4960hq)
    >   * combo=500,CPU=0.6% ± 0.2%
    >   * combo=1000,CPU=1.5% ± 0.5%
    >   * combo=4000,CPU=7% ± 1.2%
    >   <br>
    >   Beatmap parsing is main profile problem and there no good method to deal with,I always optimze plugins and oppai :D

*   **Q**:Why PP displayer cant calculate any/some beatmap?<br>
    **A**:Please check those:
    > * ORTDP/RTPP is init successfully.
    > * Your osu! version is supported by rtpp/ortdp.(suggest update osu!&rtpp&ortpp to lastest verion)
    > * ORTDP is init finder successfully.
    > * Beatmap file path isnt custom path,or ortdp will not found.