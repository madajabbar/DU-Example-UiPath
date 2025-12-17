# UiPath Document Understanding Demo

Proyek ini adalah demonstrasi implementasi **UiPath Document Understanding (DU)** untuk mengklasifikasikan dan mengekstrak data dari dokumen KTP (ID Cards) dan Invoice menggunakan AI-powered Document Understanding framework.

## 📋 Daftar Isi

- [Tentang Proyek](#-tentang-proyek)
- [Fitur Utama](#-fitur-utama)
- [Prasyarat](#-prasyarat)
- [Struktur Proyek](#-struktur-proyek)
- [Cara Setup](#-cara-setup)
- [Cara Penggunaan](#-cara-penggunaan)
- [Konfigurasi Document Understanding](#-konfigurasi-document-understanding)
- [Output](#-output)
- [Troubleshooting](#-troubleshooting)

## 📖 Tentang Proyek

Proyek ini mendemonstrasikan kemampuan UiPath Document Understanding untuk:
- **Mengklasifikasikan** dokumen secara otomatis (KTP atau Invoice)
- **Mengekstrak** data terstruktur dari dokumen menggunakan ML Models
- **Validasi** data yang diekstrak melalui Action Center
- **Menyimpan** hasil ekstraksi ke Excel atau sistem lainnya

Dokumen yang didukung:
1. **KTP (Kartu Tanda Penduduk)** - ID Cards Indonesia
2. **Invoice ITB** - Dokumen invoice/tagihan

## ✨ Fitur Utama

### 1. Document Classification
- Klasifikasi otomatis tipe dokumen menggunakan UiPath Classifier
- Mendukung multiple document types
- Confidence threshold: 50%

### 2. Data Extraction
- Ekstraksi field-level data dari dokumen
- Support untuk structured dan semi-structured documents
- ML-based extraction dengan pre-trained models

### 3. Human-in-the-Loop Validation
- Integrasi dengan UiPath Action Center
- Validation task untuk data yang memerlukan review manual
- Configurable confidence threshold (95% default untuk KTP)

### 4. Cloud Storage Integration
- Upload dokumen ke UiPath Storage Bucket
- Download dan processing dari cloud storage
- Support untuk batch processing

### 5. Excel Export
- Export hasil ekstraksi ke Excel
- Structured data output
- Ready untuk integrasi dengan sistem downstream

## 🔧 Prasyarat

### Software Requirements
- **UiPath Studio** versi 24.10.0 atau lebih baru
- **.NET Framework** sesuai requirement UiPath
- **UiPath Orchestrator** account dengan akses ke:
  - Document Understanding service
  - Storage Bucket service
  - Action Center

### UiPath Packages
Proyek ini menggunakan package berikut (sudah terdefinisi di `project.json`):
```json
{
  "UiPath.DocumentUnderstanding.Activities": "[2.9.3]",
  "UiPath.Excel.Activities": "[2.23.4]",
  "UiPath.Mail.Activities": "[1.23.1]",
  "UiPath.System.Activities": "[24.10.0]",
  "UiPath.Testing.Activities": "[24.10.0]",
  "UiPath.UIAutomation.Activities": "[24.10.0]"
}
```

### Cloud Configuration
Anda memerlukan konfigurasi berikut di UiPath Cloud:
- **Project ID**: `912ab090-7a66-ef11-bdfd-000d3a4bdaa3`
- **Classifier ID**: `f2b7b21a-a869-ef11-bdfd-00224886b144`
- **Document Types**:
  - ID Cards: `f0b7b21a-a869-ef11-bdfd-00224886b144`
  - Invoice ITB: `f1b7b21a-a869-ef11-bdfd-00224886b144`
- **Storage Bucket**: `du_StorageTest` atau `du_storage_bucket`
- **Folder**: Sesuai dengan workspace Anda

## 📁 Struktur Proyek

```
DU_Demo/
├── Main.xaml                 # Workflow utama untuk processing dokumen
├── Upload.xaml               # Workflow untuk upload file ke storage
├── project.json              # Konfigurasi proyek dan dependencies
├── README.md                 # Dokumentasi ini
├── KTP/                      # Folder input untuk dokumen KTP
│   ├── ktp_*.png            # Sample KTP files
│   └── cara-mudah-cek-ktp-asli-atau-palsu.jpeg
├── Invoice/                  # Folder input untuk dokumen Invoice
│   └── Split*.pdf           # Sample invoice files
├── Result/                   # Folder output untuk hasil ekstraksi
├── .entities/               # DU entities configuration
├── .local/                  # Local project files
├── .objects/                # Object repository
├── .project/                # Project metadata
├── .settings/               # Project settings
└── .templates/              # Workflow templates
```

## 🚀 Cara Setup

### 1. Clone atau Download Proyek
```bash
git clone <repository-url>
cd DU_Demo
```

### 2. Buka di UiPath Studio
1. Launch **UiPath Studio**
2. Click **Open** → Navigate ke folder `DU_Demo`
3. Select `project.json`

### 3. Konfigurasi Orchestrator Connection
1. Di UiPath Studio, klik **Settings** → **Orchestrator Settings**
2. Masukkan Orchestrator URL dan authentication details
3. Connect ke workspace yang sesuai

### 4. Verifikasi Dependencies
1. UiPath Studio akan otomatis restore dependencies
2. Jika perlu manual restore: **Manage Packages** → **Restore**

### 5. Update Configuration (Opsional)
Edit `Main.xaml` jika perlu mengubah:
- **Classifier ID** dan **Extractor IDs**
- **Storage Bucket Name**
- **Orchestrator Folder Path**
- **Confidence Thresholds**

Cari bagian berikut di `Main.xaml`:
```xml
ClassifierId="f2b7b21a-a869-ef11-bdfd-00224886b144"
ProjectId="912ab090-7a66-ef11-bdfd-000d3a4bdaa3"
StorageBucketName="du_StorageTest"
```

## 📖 Cara Penggunaan

### Opsi 1: Processing Lokal (Recommended)

1. **Prepare Input Files**
   - Letakkan file KTP (PNG/JPEG) di folder `KTP/`
   - Letakkan file Invoice (PDF) di folder `Invoice/`

2. **Run Main Workflow**
   - Buka `Main.xaml`
   - Click **Run** atau tekan **F5**

3. **Monitor Execution**
   - Lihat log messages di Output panel
   - Workflow akan:
     - Iterate setiap file di folder `KTP/`
     - Classify dokumen
     - Extract data berdasarkan document type
     - Create validation task di Action Center
     - Log hasil ekstraksi

4. **Validate Data (Human-in-the-Loop)**
   - Buka **UiPath Action Center** di browser
   - Navigate ke pending validation tasks
   - Review dan correct data jika diperlukan
   - Submit validation

5. **Check Results**
   - Hasil ekstraksi akan di-log ke Output panel
   - Data dapat di-export ke Excel (uncomment bagian Excel di workflow)

### Opsi 2: Processing dari Cloud Storage

Jika menggunakan cloud storage upload:

1. **Upload Files**
   - Buka `Upload.xaml`
   - Pastikan `StorageBucketName` sesuai
   - Run workflow untuk upload files ke cloud

2. **Process from Cloud**
   - Main workflow akan retrieve files dari storage
   - Process sesuai langkah di Opsi 1

### Opsi 3: API Endpoint Processing

Workflow juga support processing via Document Understanding API endpoints:
```
Endpoint: https://cloud.uipath.com/{org}/{tenant}/du_/api/framework/projects/{projectId}/...
```

## 🔍 Konfigurasi Document Understanding

### Classifier Configuration
```yaml
Classifier ID: f2b7b21a-a869-ef11-bdfd-00224886b144
Minimum Confidence: 50%
Supported Document Types:
  - id_cards (KTP)
  - Invoice ITB
```

### Extractor Configuration

#### ID Cards (KTP)
```yaml
Document Type: f0b7b21a-a869-ef11-bdfd-00224886b144
Fields Extracted:
  - NIK (Nomor Induk Kependudukan)
  - Nama
  - Tempat/Tanggal Lahir
  - Jenis Kelamin
  - Alamat
  - RT/RW
  - Kelurahan/Desa
  - Kecamatan
  - Agama
  - Status Perkawinan
  - Pekerjaan
  - Kewarganegaraan
Validation Confidence: 95%
```

#### Invoice ITB
```yaml
Document Type: f1b7b21a-a869-ef11-bdfd-00224886b144
Fields Extracted:
  - Invoice Number
  - Date
  - Vendor Name
  - Amount
  - Line Items (Table)
  - Total
Validation: Manual review via Action Center
```

## 📊 Output

### Console Output
Workflow akan log informasi berikut:
```
Processing file: D:\Code\UiPath\Learn\DU_Demo\KTP\ktp_1271009909375462.png
Classified D:\...\ktp_1271009909375462.png as id_cards
The following data has been extracted (excluding table data): ...
```

### Excel Output (Optional)
Jika di-enable, hasil akan disimpan ke:
- Path: `Result/Hasil.xlsx`
- Sheet: Sheet1 (Header data)
- Format: DataTable dengan columns sesuai extracted fields

### Action Center Tasks
Validation tasks akan muncul di Action Center dengan:
- **Title**: "Validate Extraction ID Cards Results" atau "Validate Extraction Invoice Results"
- **Priority**: Medium
- **Catalogue**: default_du_actions

## ❗ Troubleshooting

### Issue: "Connection refused" atau "Endpoint not accessible"
**Solusi:**
- Pastikan Orchestrator connection aktif
- Verify API credentials dan permissions
- Check firewall/proxy settings

### Issue: "Classifier/Extractor not found"
**Solusi:**
- Verify Project ID dan Classifier ID di cloud
- Ensure proper permissions untuk Document Understanding service
- Check apakah ML models sudah di-train

### Issue: "Storage bucket not found"
**Solusi:**
- Create storage bucket di UiPath Cloud
- Update `StorageBucketName` di workflow
- Verify folder permissions

### Issue: "No files processed"
**Solusi:**
- Check apakah files ada di folder `KTP/` atau `Invoice/`
- Verify file format (PNG/JPEG untuk KTP, PDF untuk Invoice)
- Check file permissions

### Issue: "Validation task not appearing"
**Solusi:**
- Login ke Action Center dengan user yang sesuai
- Check orchestrator folder configuration
- Verify Action Catalog configuration

## 📝 Notes

### Commented Sections
Beberapa bagian di workflow di-comment out untuk demonstrasi:
- **Excel Export**: Uncomment untuk enable export ke Excel
- **Invoice Line Items Processing**: Uncomment untuk process table data
- **Storage Download**: Uncomment jika processing dari cloud storage

### Best Practices
1. **Confidence Thresholds**: Adjust berdasarkan accuracy requirements
2. **Validation Rules**: Configure di Action Center untuk custom validation
3. **Error Handling**: Add try-catch blocks untuk production use
4. **Logging**: Enable detailed logging untuk debugging
5. **Batch Size**: Process dalam batch untuk large volumes

## 🔗 Resources

- [UiPath Document Understanding Documentation](https://docs.uipath.com/document-understanding)
- [Action Center Guide](https://docs.uipath.com/action-center)
- [UiPath Storage Buckets](https://docs.uipath.com/orchestrator/docs/about-storage-buckets)
- [ML Skills Documentation](https://docs.uipath.com/document-understanding/docs/about-ml-skills)

## 📄 License

Project ini untuk keperluan demonstrasi dan learning.

## 👤 Author

Dibuat untuk demo Document Understanding capabilities di UiPath.

---

**Last Updated**: December 2024
**UiPath Studio Version**: 24.10.0
**Project Version**: 1.0.1
