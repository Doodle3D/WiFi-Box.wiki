<ol>
	<li>
		Check commits since previous release (tag) (using <a href="https://help.github.com/articles/comparing-commits-across-time/">Github's compare page</a>)
		<ol>
			<li>
				List things that need testing (write down in <a href="https://github.com/Doodle3D/WiFi-Box/wiki/WiFi-Box-testing">WiFi-Box-testing</a>)</li>
			<li>
				Update changelog (<a href="https://github.com/Doodle3D/doodle3d-firmware/blob/master/ReleaseNotes.md">ReleaseNotes file</a>) (draft in <a href="https://github.com/Doodle3D/WiFi-Box/wiki/WiFi-Box-testing">WiFi-Box-testing</a>)</li>
		</ol>
	</li>
	<li>
		Beta release
		<ol>
			<li>
				Check for all customfeeds (client, firmware, print3d):
				<ol>
					<li>
						You're in the right branch (usually develop)</li>
					<li>
						You have the latest commits</li>
				</ol>
			</li>
			<li>
				Build image</li>
			<li>
				Perform basic tests</li>
			<li>
				(When issues arise, fix issues)</li>
			<li>
				Update <a href="https://github.com/Doodle3D/doodle3d-firmware/blob/develop/src/FIRMWARE-VERSION">version</a> &amp; <a href="https://github.com/Doodle3D/doodle3d-firmware/blob/develop/ReleaseNotes.md">Releasenotes</a> for beta release</li>
			<li>
				Build image</li>
			<li>
				Upload beta firmware update (<a href="https://github.com/Doodle3D/doodle3d-firmware/blob/master/extra/scripts/publish-wifibox-release.lua">using release script</a>)</li>
			<li>
				Test updating</li>
			<li>
				Add tags (<a href="https://help.github.com/articles/creating-releases/">by creating a release on github</a>) to git repo's. We follow <a href="http://semver.org/">SemVer rules</a>.<br />
				Because a Doodle3D-WiFiBox release includes 3 repo's we tag them all, whether there where changes or not. This way we can check what version is included in images.
<ol><li><a href="https://github.com/Doodle3D/doodle3d-firmware/releases">doodle3d-firmware/releases</a></li>
<li><a href="https://github.com/Doodle3D/doodle3d-client/releases">doodle3d-client/releases</a></li>
<li><a href="https://github.com/Doodle3D/print3d/releases">print3d/releases</a></li>
</ol>

</li>
		</ol>
	</li>
	<li>
		Stable release
		<ol>
			<li>
				<a href="http://kladblok.planb.coop/p/doodle3d-test">Test</a> (on multiple devices and browsers)&nbsp;</li>
			<li>
				(When issues arise, fix issues)</li>
			<li>
				Update <a href="https://github.com/Doodle3D/doodle3d-firmware/blob/master/src/FIRMWARE-VERSION">version</a> &amp; <a href="https://github.com/Doodle3D/doodle3d-firmware/blob/master/ReleaseNotes.md">Releasenotes</a> for stable release</li>
			<li>
				Build image</li>
			<li>
				Upload firmware update (<a href="https://github.com/Doodle3D/doodle3d-firmware/blob/master/extra/scripts/publish-wifibox-release.lua">using release script</a>)</li>
			<li>
				Test updating</li>
			<li>
				Merge develop into master in the git repositories</li>
			<li>
				Add tags (<a href="https://help.github.com/articles/creating-releases/">by creating a release on github</a>) to git repo's. We follow <a href="http://semver.org/">SemVer rules</a>.<br />
				Because a Doodle3D-WiFiBox release includes 3 repo's we tag them all, whether there where changes or not. This way we can check what version is included in images.
<ol><li><a href="https://github.com/Doodle3D/doodle3d-firmware/releases">doodle3d-firmware/releases</a></li>
<li><a href="https://github.com/Doodle3D/doodle3d-client/releases">doodle3d-client/releases</a></li>
<li><a href="https://github.com/Doodle3D/print3d/releases">print3d/releases</a></li>
</ol>

</li>
		</ol>
	</li>
	<li>
		If any changes have been made to the API, make sure those changes are marked with the new version (e.g. 'introduced in v...') in the <a href="/help/node/95">API documenation</a>.</li>
	<li>
		Google group &amp; Kickstarter update</li>
	<li>
		Update FAQ &amp; issues</li>
	<li>
		Update online version for <a href="https://github.com/Doodle3D/openwrt-buildroot/tree/master/flashing-device">Flashing device</a>.</li>
</ol>
