Call Center Community Edition for [Issabel v5](https://www.issabel.org/)
==========

Call Center Module for Issabel 5, updated by the Issabel community for installation on Rocky Linux 8, with PHP compatibility from 7.4 up to 8.0, supporting callback and agent modes.

Esta versión puede ser instalada en Asterisk 13, 16, 18 o 20 en IssabelPBX.

This repository is tested with Issabel 5 and Asterisk 13, 16, 18, or 20, and is no longer backward compatible with Issabel 4.

This repository is maintained by the Issabel community.

For questions and support, visit the [IssabelPBX Telegram community](https://t.me/IssabelPBXip).

Thanks to Nicolás Gudiño, Hamza, Julio Pacheco, and the Issabel Telegram community for their contributions.

## Installation

### Quick Installation — VOIPIRAN

Run the following command as `root` to start the VOIPIRAN installer:

```bash
bash <(curl -fsSL "https://raw.githubusercontent.com/voipiran/callcenter-issabel5/master/install-voipiran.sh?nocache=$(date +%s)")
```

The installer downloads the repository, runs the Issabel 5 installer in local
mode, enables the `issabeldialer` service, and reports the service status.

## Requirements

- Issabel 5 on Rocky Linux 8
- Asterisk 13, 16, 18, or 20
- Root access
- Internet access from the Issabel server

Create a backup of the Issabel configuration and databases before installing.
The installer is not intended for Issabel 4.

>You should have received a copy of the GNU General Public License
>along with this program; if not, write to the Free Software
>Foundation, Inc., 51 Franklin Street, Fifth Floor, Boston, MA 02110-1301, USA.

Trademarks
----

[Issabel](https://www.issabel.org/ "Issabel Home Page") is an open source distribution and GUI for Unified Communications systems forked from Elastix&copy;

It uses the [Asterisk©](http://www.asterisk.org/ "Asterisk Home Page") open source PBX software as its core.
