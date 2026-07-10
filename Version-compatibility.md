<p>
  This page lists which software versions are compatible with each Giswater release. Compatibility is split into two groups:
</p>

<ul>
  <li><strong>Core platform</strong> — required to install and run the QGIS plugin and database model (QGIS, PostgreSQL, PostGIS, pgRouting).</li>
  <li><strong>EPA hydraulic engines</strong> — external simulation software used when exporting and running INP files via go2epa. EPANET applies to Water Supply (WS) projects; SWMM applies to Urban Drainage (UD) projects. See <a href="https://github.com/giswater/plugin/wiki/Hydraulic-capabilities">Hydraulic capabilities</a> for the full workflow.</li>
</ul>

<h3>Core platform</h3>

<p>
  These components are required to run Giswater. PostGIS and pgRouting are PostgreSQL extensions.
</p>

<table>
  <thead>
    <tr>
      <th>Giswater Version</th>
      <th align="center">QGIS</th>
      <th align="center">PostgreSQL</th>
      <th align="center">PostGIS</th>
      <th align="center">pgRouting</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">3.5</td>
      <td align="center">3.22 – 3.28</td>
      <td align="center">10.x – 15.x</td>
      <td align="center">3.3 – 3.6</td>
      <td align="center">3.3 – 3.7</td>
    </tr>
    <tr>
      <td align="center">3.6</td>
      <td align="center">3.34.5 – 3.40</td>
      <td align="center">10.x – 17.x</td>
      <td align="center">3.3 – 3.6</td>
      <td align="center">3.3 – 3.7</td>
    </tr>
    <tr>
      <td align="center">4.X.Y (current)</td>
      <td align="center">3.34.5 – 4.x</td>
      <td align="center">16.X – 18.X</td>
      <td align="center">3.3 – 3.6</td>
      <td align="center">3.8 – 4.x</td>
    </tr>
  </tbody>
</table>

<h3>EPA hydraulic engines</h3>

<p>
  These engines are only required if you use hydraulic simulation workflows (go2epa). Inventory and OM features work without them.
</p>

<table>
  <thead>
    <tr>
      <th>Engine</th>
      <th align="center">Project type</th>
      <th align="center">Supported</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">EPANET</td>
      <td align="center">WS</td>
      <td align="center">2.2 – 3.2</td>
    </tr>
    <tr>
      <td align="center">SWMM</td>
      <td align="center">UD</td>
      <td align="center">2.0 – 5.2</td>
    </tr>
  </tbody>
</table>

<p>
  <em>These version ranges apply to all Giswater releases (3.5, 3.6, and 4.X.Y). For Giswater 3.5, EPANET is limited to 2 – 2.2.</em>
</p>

<h3>Important notes</h3>

<p>
  For Giswater 4.X.Y, pgRouting 3.8.0 or newer is required (up to 4.x). Most recent PostgreSQL distributions include a compatible version by default; however, some older distributions might not. If your installation does not include pgRouting 3.8.0 or above, you can manually install or upgrade it. For detailed instructions, refer to the <a href="https://docs.pgrouting.org/3.8/en/pgRouting-installation.html#short-version">official pgRouting installation documentation</a>.
</p>

<p>
  The supported ranges above reflect what the Giswater developers actually use and test day to day. The current development stack is <strong>PostgreSQL 18</strong> with <strong>pgRouting 4.0.1</strong> — both fall within the listed ranges and work without issues. Whenever a new PostgreSQL, PostGIS, or pgRouting release comes out, the team upgrades to it early to validate compatibility and update the table if needed.
</p>

<p>
  SWMM 5.1 (en-US) is recommended because it supports LID controls and other features used in UD projects. See <a href="https://github.com/giswater/plugin/wiki/How-to-fill-lid-controls-catalog">How to fill LID controls catalog</a> for details.
</p>
