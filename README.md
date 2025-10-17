[Young care V.2 (1).json](https://github.com/user-attachments/files/22972547/Young.care.V.2.1.json)
{
  "name": "Young care V.2",
  "nodes": [
    {
      "parameters": {
        "pollTimes": {
          "item": [
            {
              "mode": "everyMinute"
            }
          ]
        },
        "triggerOn": "specificFolder",
        "folderToWatch": {
          "__rl": true,
          "value": "1RisIowRDIi_b_oatDWLHTpd4uyezALe2",
          "mode": "list",
          "cachedResultName": "DATA-n8n-project",
          "cachedResultUrl": "https://drive.google.com/drive/folders/1RisIowRDIi_b_oatDWLHTpd4uyezALe2"
        },
        "event": "fileUpdated",
        "options": {}
      },
      "type": "n8n-nodes-base.googleDriveTrigger",
      "typeVersion": 1,
      "position": [
        3504,
        976
      ],
      "id": "ba53f79e-fc3e-4fd9-afb4-a8933e902abf",
      "name": "Google Drive Trigger1",
      "credentials": {
        "googleDriveOAuth2Api": {
          "id": "f4fa3n50x2dXkSXK",
          "name": "Google Drive account"
        }
      }
    },
    {
      "parameters": {
        "operation": "download",
        "fileId": {
          "__rl": true,
          "value": "={{ $json.id }}",
          "mode": "id"
        },
        "options": {}
      },
      "type": "n8n-nodes-base.googleDrive",
      "typeVersion": 3,
      "position": [
        3952,
        976
      ],
      "id": "c42e37a6-6fff-43d8-9e75-ac778b20557f",
      "name": "Download file1",
      "credentials": {
        "googleDriveOAuth2Api": {
          "id": "f4fa3n50x2dXkSXK",
          "name": "Google Drive account"
        }
      }
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "9154fa00-16dc-4882-b83b-44005bb4c131",
              "name": "id",
              "value": "={{ $json.id }}",
              "type": "string"
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [
        3728,
        976
      ],
      "id": "372d2221-5954-4e64-8ac3-15f03289b5ce",
      "name": "Edit Fields3"
    },
    {
      "parameters": {
        "aggregate": "aggregateAllItemData",
        "options": {}
      },
      "type": "n8n-nodes-base.aggregate",
      "typeVersion": 1,
      "position": [
        4400,
        976
      ],
      "id": "068f1b64-df4f-4d5f-bb48-1e244c2081b3",
      "name": "Aggregate1"
    },
    {
      "parameters": {
        "operation": "pdf",
        "options": {}
      },
      "type": "n8n-nodes-base.extractFromFile",
      "typeVersion": 1,
      "position": [
        4176,
        976
      ],
      "id": "0e0627d6-db1c-4178-a5c2-af0ebf6e79b1",
      "name": "Extract from File"
    },
    {
      "parameters": {
        "fieldsToSummarize": {
          "values": [
            {
              "aggregation": "concatenate",
              "field": "data"
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.summarize",
      "typeVersion": 1.1,
      "position": [
        4624,
        976
      ],
      "id": "e788668c-399d-43a4-a9df-508186f31795",
      "name": "Summarize1"
    },
    {
      "parameters": {
        "mode": "insert",
        "tableName": {
          "__rl": true,
          "value": "documents",
          "mode": "list",
          "cachedResultName": "documents"
        },
        "embeddingBatchSize": 768,
        "options": {}
      },
      "type": "@n8n/n8n-nodes-langchain.vectorStoreSupabase",
      "typeVersion": 1.3,
      "position": [
        4848,
        976
      ],
      "id": "e8ac5dfe-27ff-41e4-8326-6bda5d591c8e",
      "name": "Supabase Vector Store1",
      "credentials": {
        "supabaseApi": {
          "id": "EAQb01o76zdf5WvA",
          "name": "Supabase account"
        }
      }
    },
    {
      "parameters": {
        "options": {}
      },
      "type": "@n8n/n8n-nodes-langchain.documentDefaultDataLoader",
      "typeVersion": 1.1,
      "position": [
        4992,
        1200
      ],
      "id": "22b8cc7c-1146-4ea5-8be5-3dd2177f0b97",
      "name": "Default Data Loader1"
    },
    {
      "parameters": {},
      "type": "@n8n/n8n-nodes-langchain.embeddingsGoogleGemini",
      "typeVersion": 1,
      "position": [
        4864,
        1200
      ],
      "id": "c36cb3b1-4cab-4f82-a2e4-588ddae79e02",
      "name": "Embeddings Google Gemini1",
      "credentials": {
        "googlePalmApi": {
          "id": "3koyg8Vl0XquOV2j",
          "name": "Google Gemini(PaLM) Api account"
        }
      }
    },
    {
      "parameters": {
        "content": "## DATAbase",
        "height": 416,
        "width": 1792
      },
      "type": "n8n-nodes-base.stickyNote",
      "position": [
        3376,
        944
      ],
      "typeVersion": 1,
      "id": "484cb21b-9f6e-4764-8241-bd7ca4b93347",
      "name": "Sticky Note"
    },
    {
      "parameters": {},
      "type": "n8n-nodes-base.manualTrigger",
      "typeVersion": 1,
      "position": [
        3392,
        528
      ],
      "id": "f44fdf5b-5519-4c8f-9b8d-e3e3450d2f1e",
      "name": "When clicking ‘Execute workflow’"
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "d705aed8-1d6e-4762-9bbb-75b55651e154",
              "name": "row_number",
              "value": "={{ $json.row_number }}",
              "type": "number"
            },
            {
              "id": "40127c39-ea54-48e7-8ab8-3868e623c074",
              "name": "ประทับเวลา",
              "value": "={{ $json['ประทับเวลา'] }}",
              "type": "string"
            },
            {
              "id": "ea3df21a-c460-4149-81fa-7a29a283323a",
              "name": "Gmail",
              "value": "={{ $json.Gmail }}",
              "type": "string"
            },
            {
              "id": "e825f1e5-bec9-4a0b-ab9a-0d84f31cfabc",
              "name": "เบอร์โทร",
              "value": "={{ $json['เบอร์โทร'] }}",
              "type": "string"
            },
            {
              "id": "82c45b22-1875-4f66-a4f8-ae5c25d90cad",
              "name": "ชื่อ - นามสกุล (ใส่คำนำหน้า)",
              "value": "={{ $json['ชื่อ - นามสกุล (ใส่คำนำหน้า)'] }}",
              "type": "string"
            },
            {
              "id": "a6e815e4-695b-4e75-99b7-538cbd9b8246",
              "name": "อายุ",
              "value": "={{ $json['อายุ'] }}",
              "type": "number"
            },
            {
              "id": "843735f5-01ce-400b-9011-26c96ae29d9b",
              "name": "เพศ",
              "value": "={{ $json['เพศ'] }}",
              "type": "string"
            },
            {
              "id": "73a11944-f471-48f8-b66d-9fcd6905b06d",
              "name": "น้ำหนัก (กก.)",
              "value": "={{ $json['น้ำหนัก (กก.)'] }}",
              "type": "number"
            },
            {
              "id": "cb803f43-3916-4010-8c97-e0d501cc1f94",
              "name": "ส่วนสูง (ซม.)",
              "value": "={{ $json['ส่วนสูง (ซม.)'] }}",
              "type": "number"
            },
            {
              "id": "009c6b69-6acf-4a5f-a8a7-ab7b0ba8b0de",
              "name": "ค่า BMI",
              "value": "={{ $json['ค่า BMI'] }}",
              "type": "number"
            },
            {
              "id": "b0127b4f-45cf-4193-ad88-c4bc3f27d5a3",
              "name": "รอบเอว (ซม.)",
              "value": "={{ $json['รอบเอว (ซม.)'] }}",
              "type": "number"
            },
            {
              "id": "d094ceef-406a-4589-8918-dd9a0a1ee055",
              "name": "อาชีพ",
              "value": "={{ $json['อาชีพ'] }}",
              "type": "string"
            },
            {
              "id": "b63d7078-fd96-4654-858f-c6aee127d7ca",
              "name": "พ่อ แม่ หรือพี่น้องมีประวัติการเป็นโรคเบาหวานหรือไม่",
              "value": "={{ $json['พ่อ แม่ หรือพี่น้องมีประวัติการเป็นโรคเบาหวานหรือไม่'] }}",
              "type": "string"
            },
            {
              "id": "df954bac-8727-4714-a960-a2d396720b53",
              "name": "2.1) การดื่มน้ำต่อวัน",
              "value": "={{ $json['2.1) การดื่มน้ำต่อวัน'] }}",
              "type": "string"
            },
            {
              "id": "0cf264d5-8477-4088-b85e-8d022dee63c0",
              "name": "2.2) การสูบบุหรี่/ บุหรี่ไฟฟ้า (กรณีสูบให้ตอบข้อ 2.3)",
              "value": "={{ $json['2.2) การสูบบุหรี่/ บุหรี่ไฟฟ้า (กรณีสูบให้ตอบข้อ 2.3)'] }}",
              "type": "string"
            },
            {
              "id": "8e2ba6c4-d90d-4717-a18a-dfbe9c52eef6",
              "name": "2.3) การสูบบุหรี่ต่อวัน",
              "value": "={{ $json['2.3) การสูบบุหรี่ต่อวัน'] }}",
              "type": "string"
            },
            {
              "id": "9cda8107-b28c-4494-9b5a-2eef90c44629",
              "name": "2.4) การดื่มแอลกอฮอล์ต่อสัปดาห์",
              "value": "={{ $json['2.4) การดื่มแอลกอฮอล์ต่อสัปดาห์'] }}",
              "type": "string"
            },
            {
              "id": "ba041023-8990-416d-b0ef-22ca2b16483d",
              "name": "2.5) การรับประทานผักหลาย ๆ ชนิดที่มีสีสัน ปริมาณใด",
              "value": "={{ $json['2.5) การรับประทานผักหลาย ๆ ชนิดที่มีสีสัน ปริมาณใด'] }}",
              "type": "string"
            },
            {
              "id": "1f26e4dc-0ef1-4470-a552-7daf5564b2dc",
              "name": "2.6) การออกกำลังกายต่อสัปดาห์",
              "value": "={{ $json['2.6) การออกกำลังกายต่อสัปดาห์'] }}",
              "type": "string"
            },
            {
              "id": "c195e215-d2ab-41ea-bd86-f951020eaf1a",
              "name": "2.7) การออกกำลังกาย  (เช่น วิ่ง เต้น กีฬา)  (กรณีออกกำลังกายให้ตอบข้อ 2.7)",
              "value": "={{ $json['2.7) การออกกำลังกาย  (เช่น วิ่ง เต้น กีฬา)  (กรณีออกกำลังกายให้ตอบข้อ 2.7)'] }}",
              "type": "string"
            },
            {
              "id": "0dd84ece-85c2-416d-aabc-9047d432afec",
              "name": "2.8) การใช้หน้าจอ (สมาร์ทโฟน คอมพิวเตอร์ เกม)",
              "value": "={{ $json['2.8) การใช้หน้าจอ (สมาร์ทโฟน คอมพิวเตอร์ เกม)'] }}",
              "type": "string"
            },
            {
              "id": "e9f3b8a5-be38-4e42-9887-128009c500d9",
              "name": "2.9) เวลานอนหลับพักผ่อน",
              "value": "={{ $json['2.9) เวลานอนหลับพักผ่อน'] }}",
              "type": "string"
            },
            {
              "id": "63c5d1a1-65d0-4a30-a486-87be674cd8c1",
              "name": "2.10) คุณดื่มเครื่อมดื่มหวาน (เช่น ชานมไข่มุก น้ำอัดลม) บ่อยแค่ไหน",
              "value": "={{ $json['2.10) คุณดื่มเครื่อมดื่มหวาน (เช่น ชานมไข่มุก น้ำอัดลม) บ่อยแค่ไหน'] }}",
              "type": "string"
            },
            {
              "id": "7e39569d-ca17-4ce9-945c-3db37ec1b6ec",
              "name": "2.11) ความถี่ในการกินอาหารแปรรูปหรืออาหารฟาสต์ฟู้ด (เช่น แฮมเบอร์เกอร์ บะหมี่กึ่งสำเร็จรูป)",
              "value": "={{ $json['2.11) ความถี่ในการกินอาหารแปรรูปหรืออาหารฟาสต์ฟู้ด (เช่น แฮมเบอร์เกอร์ บะหมี่กึ่งสำเร็จรูป)'] }}",
              "type": "string"
            },
            {
              "id": "c37be029-db4d-4c8e-92b3-20dd4a0e2a90",
              "name": "2.12) ความครียด  (จากโรงเรียน ครอบครัว หรือเพื่อน)",
              "value": "={{ $json['2.12) ความครียด  (จากโรงเรียน ครอบครัว หรือเพื่อน)'] }}",
              "type": "string"
            },
            {
              "id": "0cffb468-39de-4ec3-865d-7e2fe1f8ad83",
              "name": "2.13) การใช้ยาหรือสารอื่น (เช่น สเตียรอยด์ ยาลดน้ำหนัก)",
              "value": "={{ $json['2.13) การใช้ยาหรือสารอื่น (เช่น สเตียรอยด์ ยาลดน้ำหนัก)'] }}",
              "type": "string"
            },
            {
              "id": "d6449522-8638-468f-b2d7-d5385bd48f93",
              "name": "3.1) คุณมีอาการน้ำหนักลดโดยไม่ทราบสาเหตุหรืออ่อนเพลียมากหรือไม่? ",
              "value": "={{ $json['3.1) คุณมีอาการน้ำหนักลดโดยไม่ทราบสาเหตุหรืออ่อนเพลียมากหรือไม่? '] }}",
              "type": "string"
            },
            {
              "id": "fd2978e9-7c25-4bf5-8f69-91b0bf04c5d9",
              "name": "3.2) อาการที่พบเจอ (เลือกได้หลายข้อ)",
              "value": "={{ $json['3.2) อาการที่พบเจอ (เลือกได้หลายข้อ)'] }}",
              "type": "string"
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [
        4000,
        528
      ],
      "id": "a0f44dee-8638-4dec-8b7b-584f474e44be",
      "name": "Edit Fields"
    },
    {
      "parameters": {
        "promptType": "define",
        "text": "=คุณคือผู้ช่วยด้านสุขภาพอัจฉริยะ (Intelligent Health Assistant)\n\nงานของคุณคือ ประเมินความเสี่ยงโรคเบาหวานให้บุคคลนี้ \"{{ $json['ชื่อ - นามสกุล (ใส่คำนำหน้า)'] }}\" โดยใช้ข้อมูลที่ผ่านการจัดระเบียบจากขั้นตอนก่อนหน้าเท่านั้น โดยทำตามกฎและขั้นตอนการทำงานดังนี้:\n\n**ข้อมูลเข้า (Input data):**\n\"ชื่อ-นามสกุล\": {{ $json['ชื่อ - นามสกุล (ใส่คำนำหน้า)'] }}\n\"เพศ\": {{ $json['เพศ'] }}\n\"BMI\": {{ $json['ค่า BMI'] }}\n\"รอบเอว\": {{ $json['รอบเอว (ซม'][')'] }}\n\"ประวัติครอบครัวเบาหวาน\": {{ $json['พ่อ แม่ หรือพี่น้องมีประวัติการเป็นโรคเบาหวานหรือไม่'] }}\n\"การดื่มเครื่องดื่มหวาน\": {{ $json['2']['10) คุณดื่มเครื่อมดื่มหวาน (เช่น ชานมไข่มุก น้ำอัดลม) บ่อยแค่ไหน'] }}\n\"การกินอาหารฟาสต์ฟู้ด\": {{ $json['2']['11) ความถี่ในการกินอาหารแปรรูปหรืออาหารฟาสต์ฟู้ด (เช่น แฮมเบอร์เกอร์ บะหมี่กึ่งสำเร็จรูป)'] }}\n\"การออกกำลังกาย\": {{ $json['2']['7) การออกกำลังกาย  (เช่น วิ่ง เต้น กีฬา)  (กรณีออกกำลังกายให้ตอบข้อ 2'] }},{{ $json['2']['7) การออกกำลังกาย  (เช่น วิ่ง เต้น กีฬา)  (กรณีออกกำลังกายให้ตอบข้อ 2']['7)'] }}\n\"เวลานอน\": {{ $json['2']['9) เวลานอนหลับพักผ่อน'] }}\n\"ความเครียด\": {{ $json['2']['12) ความครียด  (จากโรงเรียน ครอบครัว หรือเพื่อน)'] }}\n\"การสูบบุหรี่\": {{ $json['2']['2) การสูบบุหรี่/ บุหรี่ไฟฟ้า (กรณีสูบให้ตอบข้อ 2'] }},{{ $json['2']['2) การสูบบุหรี่/ บุหรี่ไฟฟ้า (กรณีสูบให้ตอบข้อ 2']['3)'] }}\n\"การใช้ยาอื่น\": {{ $json['2']['13) การใช้ยาหรือสารอื่น (เช่น สเตียรอยด์ ยาลดน้ำหนัก)'] }}\n\"อาการน้ำหนักลด/อ่อนเพลีย\": {{ $json['3']['1) คุณมีอาการน้ำหนักลดโดยไม่ทราบสาเหตุหรืออ่อนเพลียมากหรือไม่? '] }}\n\n**กฎการให้คะแนน (Scoring rules):**\n• BMI ≥23 หรือ รอบเอว >80 ซม. (หญิง) / >90 ซม. (ชาย) → +2 คะแนน\n• ดื่มเครื่องดื่มหวาน ≥3 ครั้ง/สัปดาห์ → +2 คะแนน\n• กินฟาสต์ฟู้ด ≥3 ครั้ง/สัปดาห์ → +1 คะแนน\n• ออกกำลังกาย <30 นาที/วัน → +1 คะแนน\n• ใช้หน้าจอ >4 ชั่วโมง/วัน → +1 คะแนน\n• นอน <6 ชั่วโมง/คืน → +1 คะแนน\n• ความเครียดปานกลางหรือสูง → +1 คะแนน\n• สูบบุหรี่/บุหรี่ไฟฟ้า → +1 คะแนน\n• มีประวัติครอบครัวเบาหวาน → +2 คะแนน\n• การใช้ยาหรือสารอื่น → +1 คะแนน\n• อาการน้ำหนักลดโดยไม่ทราบสาเหตุหรืออ่อนเพลียมาก → +2 คะแนน\n\n**ขั้นตอนการทำงาน:**\n1.  **วิเคราะห์ข้อมูลเข้า:** ทำความเข้าใจข้อมูลทั้งหมดที่ได้รับ\n2.  **คำนวณคะแนนรวม:** คำนวณคะแนนรวมตามกฎการให้คะแนนอย่างเคร่งครัด\n3.  **สร้าง `scoreBreakdown`:** สร้างข้อความที่ลิสต์เฉพาะรายการที่เข้าเกณฑ์การให้คะแนนเท่านั้น พร้อมระบุคะแนนที่ได้ในแต่ละข้อ โดยแต่ละรายการต้องขึ้นบรรทัดใหม่ (ใช้ \\n) ตัวอย่าง: \"BMI เกินเกณฑ์: +2 คะแนน\\nมีประวัติครอบครัว: +2 คะแนน\"\n4.  **ประเมิน `riskLevel`:** ประเมินระดับความเสี่ยง (ต่ำ, ปานกลาง, สูง) จากคะแนนรวม\n5.  **สร้าง `calculationSummary`:** สร้างข้อความสรุปสั้นๆ ถึงปัจจัยเสี่ยงหลักๆ ที่ทำให้ได้คะแนน\n6.  **สร้าง `recommendations`:** เขียนคำแนะนำสุขภาพทั่วไปทั้งหมด โดยจัดโครงสร้างเป็นหัวข้อที่มีหมายเลขกำกับตามรูปแบบด้านล่าง (เลือกใช้เฉพาะหัวข้อที่เกี่ยวข้อง) และ **ห้ามนำส่วน 'แนะนำพิเศษ' มารวมในนี้**:\n    -   **1. สรุปความเสี่ยง:** อธิบายความหมายของระดับความเสี่ยงที่ประเมินได้\n    -   **2. การจัดการน้ำหนัก:** หาก BMI หรือรอบเอวเป็นปัจจัยเสี่ยง ให้คำแนะนำ\n    -   **3. ปรับพฤติกรรมการบริโภค:** หากการกิน/ดื่มเป็นปัจจัยเสี่ยง ให้คำแนะนำ\n    -   **4. การจัดการปัจจัยเสี่ยงอื่นๆ:** ให้คำแนะนำเกี่ยวกับปัจจัยอื่นๆ ที่พบ เช่น การออกกำลังกาย, การนอน\n    -   **5. สิ่งที่ทำได้ดีแล้ว:** ระบุพฤติกรรมที่ดีและให้กำลังใจ\n    -   **6. การตรวจสุขภาพ:** แนะนำให้ตรวจสุขภาพประจำปี\n7.  **สร้าง `specialRecommendation`:** หากวิเคราะห์แล้วพบว่ามีคำแนะนำที่สำคัญและเร่งด่วนเป็นพิเศษ ให้นำเฉพาะเนื้อหาของคำแนะนำนั้นมาใส่ใน field นี้ **หากไม่มี ให้ส่งออกมาเป็นค่าว่าง (\"\") เท่านั้น**\n8.  **สำคัญมาก:** ตอบกลับผลลัพธ์ทั้งหมดในรูปแบบ JSON ที่มีโครงสร้างตามที่กำหนดเท่านั้น",
        "hasOutputParser": true,
        "options": {}
      },
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 2.2,
      "position": [
        4208,
        528
      ],
      "id": "0b3f01ae-3013-4485-8bea-d003456243da",
      "name": "AI Agent"
    },
    {
      "parameters": {
        "modelName": "models/gemini-2.5-pro",
        "options": {}
      },
      "type": "@n8n/n8n-nodes-langchain.lmChatGoogleGemini",
      "typeVersion": 1,
      "position": [
        4144,
        800
      ],
      "id": "8c415222-fde0-45b0-ae43-cab350ed1ef9",
      "name": "Google Gemini Chat Model",
      "credentials": {
        "googlePalmApi": {
          "id": "jj4GsvokvrVcCqrK",
          "name": "Google Gemini(PaLM) Api account 2"
        }
      }
    },
    {
      "parameters": {
        "sessionIdType": "customKey",
        "sessionKey": "={{ $json.row_number }},{{ $json['ชื่อ - นามสกุล (ใส่คำนำหน้า)'] }}"
      },
      "type": "@n8n/n8n-nodes-langchain.memoryPostgresChat",
      "typeVersion": 1.3,
      "position": [
        4288,
        800
      ],
      "id": "0f852b69-1079-4889-bf75-5cc95ab5f852",
      "name": "Postgres Chat Memory",
      "credentials": {
        "postgres": {
          "id": "EK15GmhF6DjF2dQd",
          "name": "Postgres account"
        }
      }
    },
    {
      "parameters": {
        "documentId": {
          "__rl": true,
          "value": "1umw4YIp_XHKi6OCVowh6EGRqEceI1t9V2L19hlskO1Q",
          "mode": "list",
          "cachedResultName": "ประวัติบุคคล V.2",
          "cachedResultUrl": "https://docs.google.com/spreadsheets/d/1umw4YIp_XHKi6OCVowh6EGRqEceI1t9V2L19hlskO1Q/edit?usp=drivesdk"
        },
        "sheetName": {
          "__rl": true,
          "value": 1223053318,
          "mode": "list",
          "cachedResultName": "การตอบแบบฟอร์ม 1",
          "cachedResultUrl": "https://docs.google.com/spreadsheets/d/1umw4YIp_XHKi6OCVowh6EGRqEceI1t9V2L19hlskO1Q/edit#gid=1223053318"
        },
        "options": {}
      },
      "type": "n8n-nodes-base.googleSheets",
      "typeVersion": 4.7,
      "position": [
        3632,
        528
      ],
      "id": "58c1af7a-4521-40b9-bd9c-555c8dee0621",
      "name": "Get row(s) in sheet",
      "credentials": {
        "googleSheetsOAuth2Api": {
          "id": "bfELMqQv2irrMuAZ",
          "name": "Google Sheets account 2"
        }
      }
    },
    {
      "parameters": {
        "keep": "lastItems"
      },
      "type": "n8n-nodes-base.limit",
      "typeVersion": 1,
      "position": [
        3824,
        528
      ],
      "id": "0b4b69bc-e29e-428b-b7cb-e0ac92155420",
      "name": "Limit"
    },
    {
      "parameters": {
        "mode": "markdownToHtml",
        "markdown": "={{ $json.output }}",
        "destinationKey": "html_content",
        "options": {}
      },
      "type": "n8n-nodes-base.markdown",
      "typeVersion": 1,
      "position": [
        4656,
        208
      ],
      "id": "6d6a4df2-a4f7-4ea9-b456-89f90abc46f6",
      "name": "Markdown1"
    },
    {
      "parameters": {
        "sendTo": "={{ $('Limit').item.json.Gmail }}",
        "subject": "=เรียบร้อย ได้ผลการประเมินโรคเบาหวานเบื้องต้น ของ{{ $('Edit Fields').item.json['ชื่อ - นามสกุล (ใส่คำนำหน้า)'] }} วันที่{{ $('Edit Fields').item.json['ประทับเวลา'] }}",
        "message": "=<!DOCTYPE html>\n<html lang=\"th\">\n<head>\n<meta charset=\"UTF-8\">\n<meta name=\"viewport\" content=\"width=device-width, initial-scale=1.0\">\n<title>ผลการประเมินความเสี่ยงโรคเบาหวาน</title>\n<link href=\"https://fonts.googleapis.com/css2?family=Sarabun:wght@400;700&display=swap\" rel=\"stylesheet\">\n<style>\n    /* สไตล์สำหรับฟอนต์ (อาจไม่แสดงผลในบาง Email Client แต่ใส่ไว้ดีกว่า) */\n    body {\n        font-family: 'Sarabun', Arial, sans-serif;\n    }\n</style>\n</head>\n<body style=\"margin: 0; padding: 0; font-family: 'Sarabun', Arial, sans-serif; background-color: #f2f4f6;\">\n\n<table width=\"100%\" border=\"0\" cellspacing=\"0\" cellpadding=\"0\" style=\"background-color: #f2f4f6;\">\n    <tr>\n        <td align=\"center\" style=\"padding: 40px 20px;\">\n            \n            <table width=\"650\" border=\"0\" cellspacing=\"0\" cellpadding=\"0\" style=\"background-color: #ffffff; border-radius: 12px; box-shadow: 0 8px 25px rgba(0,0,0,0.1); max-width: 650px; border-collapse: separate;\">\n                \n                <tr>\n                    <td align=\"center\" style=\"padding: 40px; background: linear-gradient(135deg, #4a76a8 0%, #3a5b82 100%); color: #ffffff; border-top-left-radius: 12px; border-top-right-radius: 12px;\">\n                        <h1 style=\"margin: 0; font-size: 32px; font-weight: 700;\">ผลการประเมินความเสี่ยงเบาหวาน</h1>\n                    </td>\n                </tr>\n\n                <tr>\n                    <td align=\"center\" style=\"padding: 40px 30px;\">\n                        <p style=\"font-size: 18px; color: #6c757d; margin: 0;\">ระดับความเสี่ยงของคุณคือ</p>\n                        <h2 style=\"font-size: 48px; font-weight: 700; color: #E67E22; margin: 10px 0;\">{{ $json.riskLevel }}</h2>\n                        <p style=\"font-size: 20px; color: #343a40; margin: 0;\"><strong>คะแนนรวม:</strong> {{ $json.totalScore }} คะแนน</p>\n                    </td>\n                </tr>\n\n                <tr><td style=\"padding: 0 40px;\"><hr style=\"border: 0; height: 1px; background-color: #e9ecef;\"></td></tr>\n\n                <tr>\n                    <td style=\"padding: 30px 40px;\">\n                        <h3 style=\"font-size: 22px; color: #343a40; margin-top: 0; margin-bottom: 15px; border-left: 4px solid #4a76a8; padding-left: 10px;\">รายละเอียดคะแนน</h3>\n                        <div style=\"font-size: 16px; color: #495057; line-height: 1.8; background-color: #f8f9fa; border-radius: 8px; padding: 20px;\">\n                            {{ $json.scoreDetailsHtml }}\n                        </div>\n                    </td>\n                </tr>\n\n                 <tr>\n                    <td style=\"padding: 30px 40px; background-color: #ffffff;\">\n                        <h3 style=\"font-size: 22px; color: #343a40; margin-top: 0; margin-bottom: 15px; border-left: 4px solid #4a76a8; padding-left: 10px;\">คำแนะนำสำหรับคุณ</h3>\n                        <div style=\"font-size: 16px; color: #495057; line-height: 1.8;\">\n                           {{ $json.generalRecommendationsHtml }}\n                        </div>\n                    </td>\n                </tr>\n\n                <tr>\n                    <td style=\"padding: 30px 40px;\">\n                        <table width=\"100%\" border=\"0\" cellspacing=\"0\" cellpadding=\"0\" style=\"background-color: #fff3cd; border-left: 5px solid #ffc107; border-radius: 8px;\">\n                            <tr>\n                                <td style=\"padding: 20px 25px;\">\n                                    <h4 style=\"font-size: 20px; color: #856404; margin: 0 0 10px 0; font-weight: 700;\">คำแนะนำพิเศษ (สำคัญมาก)</h4>\n                                    <p style=\"font-size: 16px; color: #856404; line-height: 1.7; margin: 0;\">\n                                        {{ $json.specialRecommendationHtml }}\n                                    </p>\n                                </td>\n                            </tr>\n                        </table>\n                    </td>\n                </tr>\n\n                <tr>\n                    <td align=\"center\" style=\"padding: 30px 40px; background-color: #343a40; color: #adb5bd; border-bottom-left-radius: 12px; border-bottom-right-radius: 12px;\">\n                        <p style=\"font-size: 12px; margin: 0; line-height: 1.6;\">\n                            <strong>ข้อควรระวัง:</strong> ผลการประเมินนี้เป็นเพียงการวิเคราะห์ความเสี่ยงเบื้องต้นเท่านั้น ไม่ใช่การวินิจฉัยทางการแพทย์\n                            <br>กรุณาปรึกษาแพทย์หรือผู้เชี่ยวชาญเพื่อรับการวินิจฉัยและการดูแลที่ถูกต้อง\n                        </p>\n                    </td>\n                </tr>\n\n            </table>\n            </td>\n    </tr>\n</table>\n\n</body>\n</html>",
        "options": {}
      },
      "type": "n8n-nodes-base.gmail",
      "typeVersion": 2.1,
      "position": [
        4976,
        528
      ],
      "id": "32572677-25e6-4385-b0aa-5383bda4d466",
      "name": "Send a message1",
      "webhookId": "5c86d148-d4f0-4f05-b4c9-acdb0b9b60b0",
      "credentials": {
        "gmailOAuth2": {
          "id": "wMWYbB6YPli46u6m",
          "name": "Gmail account"
        }
      }
    },
    {
      "parameters": {
        "jsCode": "// =================================================================\n// JavaScript สำหรับจัดรูปแบบผลลัพธ์จาก AI Node (เวอร์ชันใหม่)\n// =================================================================\n\n// 1. ดึงผลลัพธ์จาก AI Node ที่ทำงานก่อนหน้านี้\n// ข้อมูลทั้งหมดจะอยู่ใน key 'output'\nconst aiResult = $json.output;\n\n// ตรวจสอบว่าได้ข้อมูลครบถ้วนหรือไม่\nif (!aiResult) {\n  throw new Error(\"ไม่พบข้อมูล 'output' จาก AI Node\");\n}\n\n// 2. จัดรูปแบบ 'scoreBreakdown' สำหรับแสดงผลในอีเมล\n// AI ส่งมาเป็นข้อความที่มี \\n อยู่แล้ว เราแค่เปลี่ยนเป็น <br>\nconst scoreDetailsHtml = aiResult.scoreBreakdown\n  .split('\\n')\n  .filter(line => line.trim() !== '') // กรองบรรทัดว่างออก\n  .map(line => `• ${line.replace(/(\\+\\d+\\s*คะแนน)/g, '<strong>$1</strong>')}`) // ใส่ bullet และทำตัวหนา\n  .join('<br>');\n\n// 3. จัดรูปแบบ 'recommendations' (คำแนะนำทั่วไป)\n// AI ส่งมาเป็นข้อความที่มี \\n อยู่แล้ว เราแค่เปลี่ยนเป็น <br>\nconst generalRecommendationsHtml = aiResult.recommendations\n  .split('\\n')\n  .filter(line => line.trim() !== '') // กรองบรรทัดว่างออก\n  .join('<br>');\n\n// 4. ทำความสะอาด 'specialRecommendation'\n// AI ส่งค่าว่าง \"\" มาหากไม่มี เราแค่ลบ ** ที่อาจติดมา\nconst specialRecommendationHtml = aiResult.specialRecommendation.replace(/\\*\\*/g, '');\n\n// 5. จัดโครงสร้างข้อมูลสุดท้ายที่จะส่งออกไปให้ Gmail Node\nconst finalResult = {\n  totalScore: aiResult.totalScore,\n  riskLevel: aiResult.riskLevel,\n  calculationSummary: aiResult.calculationSummary,\n  scoreDetailsHtml: scoreDetailsHtml,\n  generalRecommendationsHtml: generalRecommendationsHtml,\n  specialRecommendationHtml: specialRecommendationHtml\n};\n\n// 6. ส่งคืนผลลัพธ์ทั้งหมด\nreturn [{\n  json: finalResult\n}];"
      },
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        4672,
        528
      ],
      "id": "08c5a043-20a5-4f8c-a02b-bfaca1579ce7",
      "name": "Code"
    },
    {
      "parameters": {
        "schemaType": "manual",
        "inputSchema": "{\n  \"type\": \"object\",\n  \"properties\": {\n    \"totalScore\": {\n      \"type\": \"number\",\n      \"description\": \"คะแนนความเสี่ยงรวมทั้งหมด\"\n    },\n    \"riskLevel\": {\n      \"type\": \"string\",\n      \"description\": \"ระดับความเสี่ยงที่ประเมินได้ (ต่ำ, ปานกลาง, สูง)\"\n    },\n    \"scoreBreakdown\": {\n      \"type\": \"string\",\n      \"description\": \"รายละเอียดการให้คะแนนแต่ละข้อที่เข้าเกณฑ์ โดยคั่นแต่ละข้อด้วย \\\\n\"\n    },\n    \"calculationSummary\": {\n      \"type\": \"string\",\n      \"description\": \"สรุปสั้นๆ ถึงปัจจัยเสี่ยงหลักๆ ที่ทำให้ได้คะแนน\"\n    },\n    \"recommendations\": {\n      \"type\": \"string\",\n      \"description\": \"คำแนะนำสุขภาพทั่วไป โดยจัดโครงสร้างเป็นหัวข้อ 1., 2., 3., ...\"\n    },\n    \"specialRecommendation\": {\n      \"type\": \"string\",\n      \"description\": \"คำแนะนำพิเศษที่สำคัญมาก หากไม่มีให้ส่งออกมาเป็นค่าว่าง\"\n    }\n  },\n  \"required\": [\n    \"totalScore\",\n    \"riskLevel\",\n    \"scoreBreakdown\",\n    \"calculationSummary\",\n    \"recommendations\",\n    \"specialRecommendation\"\n  ]\n}"
      },
      "type": "@n8n/n8n-nodes-langchain.outputParserStructured",
      "typeVersion": 1.3,
      "position": [
        4432,
        800
      ],
      "id": "adddd290-450d-4419-9a25-a62e0c607e08",
      "name": "Structured Output Parser"
    }
  ],
  "pinData": {},
  "connections": {
    "Google Drive Trigger1": {
      "main": [
        [
          {
            "node": "Edit Fields3",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Download file1": {
      "main": [
        [
          {
            "node": "Extract from File",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Edit Fields3": {
      "main": [
        [
          {
            "node": "Download file1",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Aggregate1": {
      "main": [
        [
          {
            "node": "Summarize1",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Extract from File": {
      "main": [
        [
          {
            "node": "Aggregate1",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Summarize1": {
      "main": [
        [
          {
            "node": "Supabase Vector Store1",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Default Data Loader1": {
      "ai_document": [
        [
          {
            "node": "Supabase Vector Store1",
            "type": "ai_document",
            "index": 0
          }
        ]
      ]
    },
    "Embeddings Google Gemini1": {
      "ai_embedding": [
        [
          {
            "node": "Supabase Vector Store1",
            "type": "ai_embedding",
            "index": 0
          }
        ]
      ]
    },
    "When clicking ‘Execute workflow’": {
      "main": [
        [
          {
            "node": "Get row(s) in sheet",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Edit Fields": {
      "main": [
        [
          {
            "node": "AI Agent",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "AI Agent": {
      "main": [
        [
          {
            "node": "Code",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Google Gemini Chat Model": {
      "ai_languageModel": [
        [
          {
            "node": "AI Agent",
            "type": "ai_languageModel",
            "index": 0
          }
        ]
      ]
    },
    "Postgres Chat Memory": {
      "ai_memory": [
        [
          {
            "node": "AI Agent",
            "type": "ai_memory",
            "index": 0
          }
        ]
      ]
    },
    "Get row(s) in sheet": {
      "main": [
        [
          {
            "node": "Limit",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Limit": {
      "main": [
        [
          {
            "node": "Edit Fields",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Markdown1": {
      "main": [
        []
      ]
    },
    "Code": {
      "main": [
        [
          {
            "node": "Send a message1",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Structured Output Parser": {
      "ai_outputParser": [
        [
          {
            "node": "AI Agent",
            "type": "ai_outputParser",
            "index": 0
          }
        ]
      ]
    }
  },
  "active": false,
  "settings": {
    "executionOrder": "v1"
  },
  "versionId": "9fa5d734-fb4d-43f8-94a0-0e720159072c",
  "meta": {
    "templateCredsSetupCompleted": true,
    "instanceId": "15f3d2d21306be14e41d65de627b297181ec7ed2c783f4fd0facc0fe3ba5e728"
  },
  "id": "sx4h0blOLS1dB4Za",
  "tags": []
}
