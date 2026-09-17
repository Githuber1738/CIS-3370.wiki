<html><head></head><body><h1>Dataset Notes — CIC-DoS2017</h1>
<h2>Overview</h2>
<p>We're using <strong>CIC-DoS2017</strong>, a labeled network flow dataset built for
denial-of-service detection research, produced by the Canadian Institute for
Cybersecurity (CIC). Flows were generated with <strong>CICFlowMeter</strong>, which is why
the feature set matches the standard CIC flow-based schema used across their
other datasets (e.g. CIC-IDS2017).</p>
<ul>
<li>Format we're working with: <code>.parquet</code></li>
<li>Rows: ~223,000 flow records</li>
<li>Columns: 78 numeric/statistical flow features + 1 <code>Label</code> column</li>
</ul>
<h2>Feature categories (CICFlowMeter output)</h2>
<p>The 78 features fall into a few broad groups:</p>
<ul>
<li><strong>Flow identifiers/timing</strong> — flow duration, timestamps</li>
<li><strong>Packet counts</strong> — total forward/backward packets</li>
<li><strong>Packet length stats</strong> — min/max/mean/std of forward and backward packet
lengths</li>
<li><strong>Flow rate stats</strong> — bytes/sec, packets/sec</li>
<li><strong>Inter-arrival time (IAT) stats</strong> — mean/std/min/max for flow, forward,
and backward directions</li>
<li><strong>Flag counts</strong> — TCP flags (SYN, ACK, FIN, PSH, URG, etc.)</li>
<li><strong>Header/segment size stats</strong></li>
<li><strong>Active/idle time stats</strong> — how long a flow was active vs. idle</li>
</ul>
<p><em>(Add exact column names here once finalized — we can pull them directly
from the parquet schema.)</em></p>
<h2>Label</h2>
<ul>
<li><code>Label</code> column distinguishes benign traffic from DoS attack traffic.</li>
<li>Total rows: <strong>222,914</strong>, no missing/null labels.</li>
<li>9 distinct label values — 1 benign class + 8 DoS attack tool/type labels:</li>
</ul>

Label | Rows | % of dataset
-- | -- | --
Benign | 208,800 | 93.67%
ddossim | 5,115 | 2.30%
slowread | 2,786 | 1.25%
slowloris | 1,858 | 0.83%
slowheaders | 1,651 | 0.74%
hulk | 747 | 0.34%
rudy | 703 | 0.32%
goldeneye | 633 | 0.28%
slowbody2 | 621 | 0.28%


<ul>
<li><strong>Class balance is heavily skewed</strong> toward Benign (~93.7%). Each attack
type individually makes up well under 3% of rows. This needs to be
accounted for in preprocessing/training (e.g. class weighting,
oversampling minority attack classes, or stratified train/test splits) —
a naive accuracy metric will be misleading on this data.</li>
</ul>
<h2>Preprocessing decisions</h2>
<p><em>(Update this section as decisions are made — e.g.)</em></p>
<ul>
<li>[ ] Handling of missing/inf values (CICFlowMeter output is known to
contain some <code>Infinity</code>/<code>NaN</code> values in rate-based columns)</li>
<li>[ ] Feature scaling/normalization approach for the LSTM input</li>
<li>[ ] Train/validation/test split strategy</li>
<li>[ ] Whether flows are treated as independent samples or grouped into
sequences for the LSTM (relevant since ODDS is LSTM-based)</li>
<li>[ ] Any features dropped (e.g. identifier columns not useful for
learning)</li>
</ul>
<h2>Source</h2>
<ul>
<li>Dataset location/download link: <em>(add here)</em></li>
<li>Local path in repo: <code>data/</code> (not committed — see root <code>.gitignore</code>)</li>
</ul>
<h2>Open questions / issues</h2>
<p><em>(Log anything unclear or blocking here as it comes up)</em></p></body></html>