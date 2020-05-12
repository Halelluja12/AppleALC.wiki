# Hướng dẫn sử dụng AppleALC kext

* Sau khi tải release build từ repo github tiến hành inject layoutID theo yêu cầu của kext AppleALC trong config 
 * Hãy chăc chắn rằng trong config của bạn tích 3 tuỳ chọn sau : config/ACPI/Fixes : FixIPIC, FixRTC, FixTIMR
 * Vào thẻ Device/Audio: Inject=No
 * Device/Properties : 
 * PciRoot(0x0)/Pci(0x1B,0x0) : device PCI root address
 * thêm 2 thuộc tính : 
 * hda-gfx : onboard-1 : string
 * layout-id : XX 			: number
Cuối cùng hãy chắc chắn rằng đã có AppleALC + Lilu kext mới nhất trong Clover và chưa đụng chạm gì tới kext gốc AppleHDA trong S/L/E