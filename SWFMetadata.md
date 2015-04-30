# Metadata

Starting with version 9, the SWF file format specification supports the inclusion of arbitrary blobs of binary data.

## FileAttributes

If the FileAttributes tag is used, it must immediately follow the SWF header. It defines a set of bit fields that configure the Flash Player. As such, it is only interpreted on the root SWF.

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 8+  | TagType = 69 |
| Reserved                  | UB[3]             | 8+  | Must be 0 |
| HasMetaData               | UB[1]             | 8+  | If set, the SWF contains metadata somewhere. This is ignored by the player, but used by search engines. |
| SWFFlagsAS3               | UB[1]             | 8+  | Set if the SWF contains AVM-2 (Tamarin) byte code. |
| SWFFlagsNoCrossDomainCache | UB[1]            | 8+  | If set, this SWF will never be placed in a cross domain cache. |
| Reserved                  | UB[1]             | 8+  | Must be 0 |
| SWFFlagsUseNetwork        | UB[1]             | 8+  | If this is a SWF running from the local drive, give it network access instead of of local access. |

## EnableTelemetry

(訳: 略)

## DefineBinaryData

(訳: 略)
