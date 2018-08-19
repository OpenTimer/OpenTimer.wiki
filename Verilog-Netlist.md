# Verilog Netlist

OpenTimer reads *gate-level* (aka structural) verilog files (.v) 
to initialize circuit netlists.
Logics are described by gates and modules only. There are no `always` blocks
or `assign` statements.

# Admissible Verilog Format

The input verilog must specify the top-level hierarchy of the design.
For now, OpenTimer uses a small set of keywords in the Verilog language.

```verilog
module <circuit_name> (       // begin module definition
  <input_name_1>, 
  ...,
  <input_name_n>,
  <output_name_1>,
  ...,
  <output_name_m>
);

input  <input_name_1>;        // begin input ports definition
...
input  <input_name_n>;        // end input ports definition

output <output_name_1>;       // begin output ports definition
...
output <output_name_m>;       // end output ports definition

wire <wire_name_1>;           // begin wire (net) definition
...
wire <wire_name_k>;           // end wire (net) definition

<cell type> <cell instance name> ( .<pin name> (<net name>), ... );
...

end module                    // end module definition
```

The admissible structure of the verilog file is to start with a module declaration, 
which defines the module interface with name `<circuit_name>`.




