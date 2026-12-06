Week 1

Tools Installation

Yosys

<img width="1286" height="807" alt="image" src="https://github.com/user-attachments/assets/2fdb8b89-0bc5-4bfc-b290-947e3bd2f81f" />

IVerilog
<img width="1277" height="800" alt="image" src="https://github.com/user-attachments/assets/c2b9b511-46af-4e6a-9927-3ddb309471af" />

GTK Wave
<img width="1282" height="800" alt="image" src="https://github.com/user-attachments/assets/cba61654-30b3-4d1b-84d6-f57e39b31c46" />

Week 2 

GTKWAVE

<img width="2934" height="1666" alt="A3BE3041-4B85-4934-9E5E-CAAF59D22036" src="https://github.com/user-attachments/assets/402e94af-e245-449e-ac9a-c29074c9da90" />

Iverilog

good_mux.v

module good_mux (input i0 , input i1 , input sel , output reg y);
always @ (*)
begin
	if(sel)
		y <= i1;
	else 
		y <= i0;
end
endmodule

tb_good_mux.v

`timescale 1ns / 1ps
module tb_good_mux;
	// Inputs
	reg i0,i1,sel;
	// Outputs
	wire y;

        // Instantiate the Unit Under Test (UUT)
	good_mux uut (
		.sel(sel),
		.i0(i0),
		.i1(i1),
		.y(y)
	);

	initial begin
	$dumpfile("tb_good_mux.vcd");
	$dumpvars(0,tb_good_mux);
	// Initialize Inputs
	sel = 0;
	i0 = 0;
	i1 = 0;
	#300 $finish;
	end

always #75 sel = ~sel;
always #10 i0 = ~i0;
always #55 i1 = ~i1;
endmodule

Yosys

<img width="1238" height="634" alt="4EA0534A-8E6A-4F71-98AF-372426D8D684_1_105_c" src="https://github.com/user-attachments/assets/5d6f06cb-a604-4127-95bf-132bc8cd4078" />
<img width="1230" height="639" alt="E1C4D3B0-A83C-4469-89AD-BAAAF7AD71B7_1_105_c" src="https://github.com/user-attachments/assets/865b3579-01c5-4ace-b61c-07dce749ba63" />
<img width="1230" height="638" alt="C3B3F010-45DD-4F4C-BA33-3640B61E2C3E_1_105_c" src="https://github.com/user-attachments/assets/5addab12-1315-424b-8ce8-01dffd4b869c" />
<img width="1234" height="637" alt="E254DEE1-C6B8-4994-A75E-027761237C66_1_105_c" src="https://github.com/user-attachments/assets/18327001-7fef-4e93-aa71-e758f2f9059f" />

Synthesise multiple module
<img width="1228" height="640" alt="B7573243-47FA-496B-8D4B-3D4FE678F5AA_1_105_c" src="https://github.com/user-attachments/assets/337a620b-1e59-4e45-a4c5-544f3d176b1e" />

FlipFlop
<img width="1232" height="637" alt="958E7776-C8F9-4CFF-8C81-5897A475792B_1_105_c" src="https://github.com/user-attachments/assets/46e07f02-d84c-4083-ac05-f428d0e677e2" />
<img width="1216" height="646" alt="DCE253BD-FFB7-4E11-A4AE-DC567501BEB0_1_105_c" src="https://github.com/user-attachments/assets/b3b57aa4-0cb6-43e5-9937-876613d3745d" />
<img width="1200" height="655" alt="FC3061CF-5112-4923-8574-93AB54ACD4CD_1_105_c" src="https://github.com/user-attachments/assets/926f56a8-ac80-41e7-b292-92c0c32ef406" />
<img width="1232" height="638" alt="A879CF26-A8B8-4F8E-8E29-D3C7DE07025F_1_105_c" src="https://github.com/user-attachments/assets/4a0a8131-7bb8-4eaa-b366-3568c83d284e" />
<img width="1234" height="637" alt="E6D73734-A284-4F25-A140-FFC32F946E3C_1_105_c" src="https://github.com/user-attachments/assets/8bdeeed7-d521-4f18-9914-70fcee4e5d97" />
<img width="2818" height="1506" alt="116EBFD5-8DE4-4714-BB6B-97D8B9517421" src="https://github.com/user-attachments/assets/8c8b0b5f-70c8-4356-bb9f-e550e584c36d" />

Multiplier
<img width="1246" height="630" alt="96328719-083D-4BDF-861F-25A698E80C62_1_105_c" src="https://github.com/user-attachments/assets/f80edfd6-7ed7-4db8-89c9-d4bc08f41bac" />

<img width="1234" height="637" alt="665BA61C-AB87-4B5C-9216-B3BD4B8FC6EC_1_105_c" src="https://github.com/user-attachments/assets/758d5f8f-954c-4737-ad3e-082466f97a46" />

Optimization
Combinational 
<img width="1206" height="651" alt="EC450A7E-F102-4D74-8232-5591588612C8_1_105_c" src="https://github.com/user-attachments/assets/413717d4-d085-49e5-bc37-f9cd04a74e4f" />
<img width="1214" height="647" alt="1B9F6C10-FA5C-448B-8341-8394FAF0333B_1_105_c" src="https://github.com/user-attachments/assets/a303d765-c290-47cc-9a03-81e870f7474d" />
<img width="2874" height="1518" alt="B3DF9C67-4B36-496C-9788-3B59D027E821" src="https://github.com/user-attachments/assets/1f4d5f93-803e-4bec-9cda-51c17563b763" />
<img width="1204" height="653" alt="EDCFD6D8-229E-49A4-985C-C7CA58133E10_1_105_c" src="https://github.com/user-attachments/assets/55366cc5-36e5-4d8d-a0df-74f95c6f5b52" />
<img width="1200" height="655" alt="49322235-5090-42F7-BCC2-BC1CF8E5F8F6_1_105_c" src="https://github.com/user-attachments/assets/748c5667-5f69-42e1-bebd-510374d350c4" />
<img width="1212" height="648" alt="24C46363-3D4F-4416-B1F3-79A81D9CCF20_1_105_c" src="https://github.com/user-attachments/assets/187421df-2c19-4f48-a0b2-c9514210ef5b" />

Sequential
<img width="1236" height="635" alt="3A2D63CD-2593-42AC-8A72-AEE6E2E096B8_1_105_c" src="https://github.com/user-attachments/assets/b9f810df-721e-44a9-b7cb-36db96582c0b" />
<img width="1228" height="640" alt="844B77DF-1B3B-4F29-9B6B-238AF5F06098_1_105_c" src="https://github.com/user-attachments/assets/6027198d-4eb3-4f38-948f-d1ac2e9876e8" />

<img width="2898" height="1538" alt="87561072-798E-4A5B-9358-A1129BD7272D" src="https://github.com/user-attachments/assets/7e3e9ab4-2651-4012-bb95-ac862d374edb" />
<img width="1230" height="639" alt="862381A9-5771-4378-941C-C6817A093801_1_105_c" src="https://github.com/user-attachments/assets/aad54140-9957-495f-b987-87b17e0b624a" />

<img width="1236" height="636" alt="348EF317-2C7C-4697-B2CA-14F7A0B1B3CC_1_105_c" src="https://github.com/user-attachments/assets/e5c98a48-c9c0-452d-b5e5-480cdcbef659" />
<img width="1218" height="645" alt="EAB9388B-2119-46B0-B692-38A600C150D0_1_105_c" src="https://github.com/user-attachments/assets/07b153eb-6c07-4d68-abd7-8eac8f342fb7" />

Counter
<img width="2786" height="1470" alt="15C78D5F-A511-4980-9991-957C9243823F" src="https://github.com/user-attachments/assets/be5dd8ff-967e-4b19-8bc8-6483495a8e2c" />

GLS, Blocking and Non Blocking
<img width="2836" height="1422" alt="C913AB1B-3CB8-4805-8E00-9A77DA2C7356" src="https://github.com/user-attachments/assets/f88e1cc7-e6f0-447c-870e-e3a774002b84" />
<img width="2586" height="1356" alt="583556DC-E51D-43BD-A881-205CCA8DBD8E" src="https://github.com/user-attachments/assets/c363cb2d-2daf-4c44-97f8-9c670e35f613" />

<img width="2844" height="1450" alt="22FF95D0-F529-4E50-BC31-884BCAD22F6F" src="https://github.com/user-attachments/assets/fe7046f1-b488-404f-9e54-e25db9bb6936" />

<img width="2712" height="1478" alt="5F678D80-579C-472A-A1A2-9148BD7C8574" src="https://github.com/user-attachments/assets/5d3573b4-3d11-4d90-a177-22600abc75eb" />

<img width="2568" height="1338" alt="F670EA4F-D543-4ECE-8A83-E5DE6EFD91A5" src="https://github.com/user-attachments/assets/4ec67f04-0b89-4982-9f6f-71fc551ce9bd" />

<img width="2772" height="1456" alt="3DD5AC1D-8977-4DE5-8DF0-A62228E6F1E1" src="https://github.com/user-attachments/assets/b670d9a8-15a2-40a8-b846-26b892ab3409" />


Week 3 BabySoC

Pre-synthesis
<img width="1255" height="782" alt="image" src="https://github.com/user-attachments/assets/a14aeb19-66da-41d3-9f12-41a88baee92e" />

Post Synthesis
<img width="1257" height="797" alt="image" src="https://github.com/user-attachments/assets/3728db0d-03fb-4955-b11f-f2e259d4afc5" />

<img width="1280" height="791" alt="image" src="https://github.com/user-attachments/assets/5037620a-3749-4215-874e-a57f8027058a" />

<img width="1201" height="791" alt="image" src="https://github.com/user-attachments/assets/16a6ebcd-bf90-4f23-a1b6-f3b44ee1ee3f" />

STA

<img width="1280" height="810" alt="image" src="https://github.com/user-attachments/assets/466983ac-8b47-4abf-b5da-66af0b4c7efc" />

BabySoC STA

<img width="1147" height="726" alt="image" src="https://github.com/user-attachments/assets/815f5e7b-f0b6-483e-9f07-2021d4b11878" />


<img width="1237" height="762" alt="image" src="https://github.com/user-attachments/assets/2b1ac8fc-5570-44b0-bc7a-3d8592e50293" />


































