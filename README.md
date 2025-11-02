# 🚀 Code Python tải dữ liệu Báo cáo Tài chính
# Sử dụng thư viện vnstock - một thư viện mã nguồn mở phổ biến
# để truy xuất dữ liệu chứng khoán Việt Nam.

# 1. Cài đặt thư viện vnstock (chỉ cần chạy một lần)
!pip install vnstock

# ---

# 2. Import các thư viện cần thiết
import pandas as pd
from vnstock import financial_flow, financial_balance_sheet, financial_income_statement

# ---

# 3. Định nghĩa tham số
# Thay 'VNM' bằng mã cổ phiếu bạn muốn tải
ticker = 'VNM'

# Loại báo cáo: 'quarter' (quý) hoặc 'year' (năm)
report_type = 'quarter' 

# Số lượng năm/quý gần nhất bạn muốn lấy (ví dụ: 4 quý gần nhất)
periods = 4

# ---

## 💰 Tải Dữ liệu Cân đối Kế toán (Balance Sheet)
print(f"Đang tải Bảng Cân đối Kế toán cho mã {ticker} ({report_type}, {periods} kỳ)...")
try:
    df_balance_sheet = financial_balance_sheet(symbol=ticker, report_type=report_type, periods=periods)
    print("✅ Đã tải thành công Cân đối Kế toán:")
    print(df_balance_sheet.head())
    print("-" * 50)
except Exception as e:
    print(f"❌ Lỗi khi tải Cân đối Kế toán: {e}")
    df_balance_sheet = pd.DataFrame() # Khởi tạo DataFrame rỗng nếu lỗi

# ---

## 📈 Tải Dữ liệu Báo cáo Thu nhập (Income Statement)
print(f"Đang tải Báo cáo Kết quả Kinh doanh cho mã {ticker} ({report_type}, {periods} kỳ)...")
try:
    df_income_statement = financial_income_statement(symbol=ticker, report_type=report_type, periods=periods)
    print("✅ Đã tải thành công Báo cáo Thu nhập:")
    print(df_income_statement.head())
    print("-" * 50)
except Exception as e:
    print(f"❌ Lỗi khi tải Báo cáo Thu nhập: {e}")
    df_income_statement = pd.DataFrame()

# ---

## 💸 Tải Dữ liệu Lưu chuyển Tiền tệ (Cash Flow)
print(f"Đang tải Báo cáo Lưu chuyển Tiền tệ cho mã {ticker} ({report_type}, {periods} kỳ)...")
try:
    df_cash_flow = financial_flow(symbol=ticker, report_type=report_type, periods=periods)
    print("✅ Đã tải thành công Lưu chuyển Tiền tệ:")
    print(df_cash_flow.head())
    print("-" * 50)
except Exception as e:
    print(f"❌ Lỗi khi tải Lưu chuyển Tiền tệ: {e}")
    df_cash_flow = pd.DataFrame()

# ---

# 4. Hiển thị tổng quan các bảng dữ liệu đã tải
print("\n--- TỔNG KẾT ---")
print(f"Kích thước Bảng Cân đối Kế toán: {df_balance_sheet.shape if not df_balance_sheet.empty else 'Không có dữ liệu'}")
print(f"Kích thước Báo cáo Thu nhập: {df_income_statement.shape if not df_income_statement.empty else 'Không có dữ liệu'}")
print(f"Kích thước Lưu chuyển Tiền tệ: {df_cash_flow.shape if not df_cash_flow.empty else 'Không có dữ liệu'}")

# Ví dụ lưu ra file Excel
# Lưu ý: Cần cài đặt thêm thư viện openpyxl nếu chưa có: !pip install openpyxl
# try:
#     with pd.ExcelWriter(f'{ticker}_BCTC_{report_type}_{periods}.xlsx') as writer:
#         df_balance_sheet.to_excel(writer, sheet_name='CanDoiKeToan', index=False)
#         df_income_statement.to_excel(writer, sheet_name='BaoCaoThuNhap', index=False)
#         df_cash_flow.to_excel(writer, sheet_name='LuuChuyenTienTe', index=False)
#     print(f"✅ Đã lưu dữ liệu ra file {ticker}_BCTC_{report_type}_{periods}.xlsx")
# except Exception as e:
#     print(f"❌ Lỗi khi lưu file Excel: {e}")
