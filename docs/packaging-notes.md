# Packaging notes

The repository was prepared from the supplied original RAR archive and five PNG screenshots. The source archive has not been changed.

- Original archive: 209 regular files (including temporary data).
- Retained design files: 165 (byte-for-byte copies).
- Omitted temporary/backup files: 44.
- All five screenshots retained without resizing or recompression; only filenames changed.

## Omitted files

The following files were excluded only from this repository copy. Keep the original archive for recovery. Each omitted .oa- backup had a corresponding active .oa file. No active design views, constraints, ADE state or library metadata were intentionally removed. Scratch directories were identified by their names; reopening the library in Cadence has not been tested.

| Path relative to the original library | Reason |
| --- | --- |
| `AND/constraint/hierDesign.oa-` | Backup with corresponding active OA file |
| `AND/constraint/hierDesign.oa.cdslck` | Cadence lock file |
| `AND/constraint/hierDesign.oa.cdslck.RHEL30.cadence.3338` | Cadence lock file |
| `AND/constraint/prop.cfg.cdslck` | Cadence lock file |
| `AND/layout/layout.oa-` | Backup with corresponding active OA file |
| `AND/schematic/sch.oa-` | Backup with corresponding active OA file |
| `AND/schematic/sch.oa.cdslck` | Cadence lock file |
| `AND/schematic/sch.oa.cdslck.RHEL30.cadence.3322` | Cadence lock file |
| `Inverter/layout/layout.oa-` | Backup with corresponding active OA file |
| `Mux_2to1/layout/layout.oa-` | Backup with corresponding active OA file |
| `Mux_2to1/schematic/sch.oa-` | Backup with corresponding active OA file |
| `Mux_2to1/schematic/sch.oa.cdslck` | Cadence lock file |
| `Mux_2to1/schematic/sch.oa.cdslck.RHEL30.cadence.3320` | Cadence lock file |
| `Mux_2to1/symbol/symbol.oa-` | Backup with corresponding active OA file |
| `Mux_2to1/symbol/symbol.oa.cdslck` | Cadence lock file |
| `Mux_2to1/symbol/symbol.oa.cdslck.RHEL30.cadence.3322` | Cadence lock file |
| `NAND/layout/layout.oa-` | Backup with corresponding active OA file |
| `NOR/layout/layout.oa-` | Backup with corresponding active OA file |
| `OR/constraint/hierDesign.oa-` | Backup with corresponding active OA file |
| `OR/constraint/hierDesign.oa.cdslck` | Cadence lock file |
| `OR/constraint/hierDesign.oa.cdslck.RHEL30.cadence.3338` | Cadence lock file |
| `OR/constraint/prop.cfg.cdslck` | Cadence lock file |
| `OR/layout/layout.oa-` | Backup with corresponding active OA file |
| `OR/schematic/sch.oa-` | Backup with corresponding active OA file |
| `OR/schematic/sch.oa.cdslck` | Cadence lock file |
| `OR/schematic/sch.oa.cdslck.RHEL30.cadence.3322` | Cadence lock file |
| `zviadragSCRATCHckAbVJ454699/layout/layout.oa` | Cadence scratch cell |
| `zviadragSCRATCHckAbVJ454699/layout/master.tag` | Cadence scratch cell |
| `zviadragSCRATCHckCiw6287005/layout/layout.oa` | Cadence scratch cell |
| `zviadragSCRATCHckCiw6287005/layout/master.tag` | Cadence scratch cell |
| `zviadragSCRATCHckDf3k987620/layout/layout.oa` | Cadence scratch cell |
| `zviadragSCRATCHckDf3k987620/layout/master.tag` | Cadence scratch cell |
| `zviadragSCRATCHckDpPJ81146/layout/layout.oa` | Cadence scratch cell |
| `zviadragSCRATCHckDpPJ81146/layout/master.tag` | Cadence scratch cell |
| `zviadragSCRATCHckzorR203873/layout/layout.oa` | Cadence scratch cell |
| `zviadragSCRATCHckzorR203873/layout/master.tag` | Cadence scratch cell |
| `zviadragSCRATCHcloqe7867731/layout/layout.oa` | Cadence scratch cell |
| `zviadragSCRATCHcloqe7867731/layout/master.tag` | Cadence scratch cell |
| `zviadragSCRATCHclpboc851623/layout/layout.oa` | Cadence scratch cell |
| `zviadragSCRATCHclpboc851623/layout/master.tag` | Cadence scratch cell |
| `zviadragSCRATCHclppwa280432/layout/layout.oa` | Cadence scratch cell |
| `zviadragSCRATCHclppwa280432/layout/master.tag` | Cadence scratch cell |
| `zviadragSCRATCHclqbuX186958/layout/layout.oa` | Cadence scratch cell |
| `zviadragSCRATCHclqbuX186958/layout/master.tag` | Cadence scratch cell |

## Validation scope

The archive was successfully extracted; retained file contents and image contents were compared against the source bytes. Repository image paths and ZIP integrity were checked. This does not constitute circuit-level simulation, DRC, LVS, PDK compatibility, or IP/licensing review.
