# 02 — Object List

`⬜` ยังไม่สร้าง · `🟨` ส่ง code แล้วรอสร้าง · `🟦` activate แล้วรอ push · `✅` อยู่ใน repo

| Object | ชนิด | ไฟล์ | Status |
|---|---|---|---|
| `ZIME001` | Package | `src/package.devc.xml` | ✅ baseline `aa44f7a` (`/src/` · FULL) |
| `ZCL_ZIME001` | Class — `is_valid_batch_format( )` ตรวจ format batch `YYMMDDNNNN` เทียบปีปัจจุบัน UTC+7 · `generate_batch_number( )` หาเลขถัดไปของ material จาก `I_Batch` | `src/zcl_zime001.clas.abap` | ✅ `aa5f697` (2026-10-05) |
| `ZCL_ZIME001` method `generate_batch_number` | สร้างเลข batch `YYMMDDNNNN` ถัดไปของ material (`I_Batch` privileged access · ไม่กรอง plant) | `src/zcl_zime001.clas.abap` | ✅ `38be34d` (2026-10-05) |
| `ZCL_ZIME001` API state | APIS — C1 · Released · Use in Key User Apps · release กลับแล้ว 2026-10-09 หลังเปลี่ยนเป็น `CREATE PRIVATE` | `src/zcl_zime001                         clas.apis.xml` | ✅ `a0148d9` |
| `ZCL_ZIME001` R-03 draft | `gc_case` · `ty_batch_allocation` · `get_batch_number( )` · `get_batch_case_a( )` · `generate_batch_number( iv_date )` · `get_current_date( )` ใช้ `ZCL_UTILITY` · Custom Logic ยังไม่เรียก | `src/zcl_zime001.clas.abap` | ✅ `1ad920a` 2026-12-02 · แยก `REF_DOC_TYPE` เป็น `REF_DOC_TYPE_PO` / `REF_DOC_TYPE_PP` · `get_ref_doc_types` (R-19) · `a1a5234` 2026-11-25 · `PO_DOCTYPE` แบบ Inclusive แทน `PO_DOCTYPE_STO` · `is_po_type_relevant` (R-18) · `f7974db` 2026-11-03 · `check_goods_receipt_item` ข้าม PO STO (`is_sto_purchase_order` · R-17) · `6c9e179` เช็ค delivery type จาก `INBOUND_DOCTYPE` ทั้ง validate VL31 / VL32 และ CASE_C (Q-58) · `9969644` VL31 ห้ามใช้ storage location ของ EWM จาก `PLANT_EWM` / `SLOC_EWM` (R-16) · `eff572a` VL32 batch ว่างไม่ validate ลบ `gc_message-batch_missing` เปิดเช็ค format และวันที่กลับ (R-15 ปิด I-05) · `86333c3` ผู้ใช้ปรับภาษาใน comment · `26beadb` เปิดการเช็ค order type ใน CASE_A กลับ เทียบ 3 ตัวแรกด้วย `is_order_type_matched` (R-14) · `343e77b` ลบเช็ค user ทดสอบแล้ว (R-13) · R-11 (`ca45433`) `set_posting_date` + `check_goods_receipt_item` (CASE_B ใช้ posting date จริง) · R-10 (`2b976b1`) `check_inbound_delivery` ตรวจ VL31 / VL32 · CASE_C replace เฉพาะ VL32 จาก actual GM date · CASE_C ใช้วันที่ปัจจุบัน (R-09 `87c29f2`) · CASE_B รับ production order (R-08 `e463163`) · `REF_DOC_TYPE` ไม่ใช้ ext · ~~ปิดการเช็ค order type ใน CASE_A ชั่วคราว (I-01 `f32839d`)~~ เปิดกลับใน R-14 · `CREATE PRIVATE` (`a0148d9`) · `determine_case` + เช็ค user ทดสอบ `gc_test_user` (ชั่วคราว) (`86a3064`) · ABAP Doc ของ `gc_case` (`fd850d9`) สรุปแต่ละ case ว่าเช็คอะไรและรองรับ app ไหน · CASE_C (`fc015ea`): inbound delivery อ้างอิง PO + `REF_DOC_TYPE` + `PO_DOCTYPE_STO` (exclude ZP25) จาก `I_PurchaseOrderAPI01` + `I_Product` + วันที่จาก schedule line บรรทัดแรก + จำเลข item แรกใน `gt_delivery_batch` · CASE_B (`b432fcc`): อ้างอิง PO + `MOVEMENT_TYPE`/`REF_DOC_TYPE` จาก constant parameter + `I_Product-IsBatchManagementRequired` + วันที่ปัจจุบัน · CASE_A ตาม log (`5628054`): ข้ามเลข order `%` · `zcl_utility=>remove_invisible_char( )` ล้าง order type · ไม่เช็ค REL |
| `ZCL_ZIME001` testclasses | ABAP Unit ของ method ตรวจ format | `src/zcl_zime001.clas.testclasses.abap` | ✅ 46 test เขียว (`ltc_batch_format` 12 · `ltc_batch_number` 14 · `ltc_inbound_delivery` 13 · `ltc_goods_receipt` 3 · `ltc_order_type` 4) `9969644` · `batch_missing` -> `blank_batch_passes` |
| `YY1_CREATE_GM_POSTING_DATE` | Custom Logic ของ BAdI `MMIM_CREATE_GM_POSTING_DATE` · เก็บ posting date (R-11) | — สำเนาใน `docs/07_log_analysis_case_b.md` | ✅ publish และทดสอบผ่าน 2026-10-12 |
| `YY1_CHECK_MATDOC_ITEM` | Custom Logic ของ BAdI `BADI_MMIM_CHECK_MATDOC_ITEM` · ตรวจ batch ของ GR กับ posting date (R-11) | — สำเนาใน `docs/07_log_analysis_case_b.md` | ✅ publish และทดสอบผ่าน 2026-10-12 |
| `YY1_SHP_DELIVERY_FINAL_CHECK` | Custom Logic ของ BAdI `LE_SHP_DELIVERY_FINAL_CHECK` · ตรวจ inbound delivery ก่อน save (R-10) | — key user ไม่ขึ้น git · สำเนาใน `docs/09_vl32_final_check.md` | ✅ publish 2026-10-12 (ผู้ใช้แจ้ง) · รอทดสอบ |
| `YY1_AFTER_BATCH_NUMBER_INT` | Custom Logic ของ BAdI `LOBM_AFTER_BATCH_NUMBER_INT` | — key user ไม่ขึ้น git · สำเนาใน `docs/04_custom_logic.md` | ✅ publish 2026-10-29 · เอาส่วน log ออกแล้ว เหลือ `determine_case` + `get_batch_number` |

## Class ที่คงไว้เพื่อความ compatible ของ API — ห้ามลบ

| Object | ชนิด | ไฟล์ | Status |
|---|---|---|---|
| `ZCL_ZIME001_LOG` | Class — public interface เท่ากับ version ที่ release 2026-10-05 (`36cd138`) · `ty_batch_allocation` + `write( is_batch_allocation iv_batch_in iv_batch_out_before iv_batch_out_after )` · method ว่าง · ไม่มี table · ไม่มี test class | `src/zcl_zime001_log.clas.abap` | ✅ `c085503` 2026-10-29 · description `Automatic Batch Creation Log` |
| `ZCL_ZIME001_LOG` API state | APIS — C1 · Released · Use in Key User Apps · **ยังไม่ตั้ง Deprecated** เผื่อใช้เก็บ log อีก · เช็คก่อนส่งมอบงาน (ดู issue log) | `src/zcl_zime001_log                     clas.apis.xml` | ✅ `c085503` |

- **ห้ามลบ ห้ามเปลี่ยนเป็น Not Released และห้ามแก้ public interface** ATC (`CL_CI_ARS_COMPATIBILITY_CHECK` 020) ตรวจทั้ง Released และ Deprecated → ลบแล้วติด priority 1 และ block transport (เจอจริง 2026-10-29)
- ลบได้ทางเดียวคือให้ SAP Support ลบ API ออกจาก snapshot ในทุกระบบที่ class ถูก transport ไปแล้ว

## ชั่วคราว (R-02) — ✅ ลบแล้ว 2026-10-29 (`68f59a3`) · class สร้างกลับใน `c085503` (ดูด้านบน)

| Object | ชนิด | ไฟล์ | Status |
|---|---|---|---|
| `ZIME001_LOG` | Database table — 1 row ต่อ 1 call ของ BAdI | `src/zime001_log.tabl.xml` | 🗑️ ลบแล้ว `68f59a3` 2026-10-29 · ATC ไม่ผ่านเพราะ rename parameter หลัง release (ไม่ต้องแก้แล้ว) |
| `ZCL_ZIME001_LOG` | Class — `write( )` INSERT ลง `ZIME001_LOG` · release C1 + Use in Key User Apps | `src/zcl_zime001_log.clas.abap` | 🗑️ ลบแล้ว `68f59a3` 2026-10-29 · ATC ไม่ผ่านเพราะ rename parameter หลัง release (ไม่ต้องแก้แล้ว) |
| `ZCL_ZIME001_LOG` API state | APIS — C1 · Released · Use in Key User Apps · ลบก่อน transport (ต้องเปลี่ยนเป็น Not Released ก่อนลบ class) | `src/zcl_zime001_log                     clas.apis.xml` | 🗑️ ลบแล้ว `68f59a3` 2026-10-29 · ATC ไม่ผ่านเพราะ rename parameter หลัง release (ไม่ต้องแก้แล้ว) |
