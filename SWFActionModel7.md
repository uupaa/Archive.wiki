# SWF 7 Action Model

## SWF 7 Action

SWF 7 では、次のアクションが使用可能です。

- ActionDefineFunction2
- ActionExtends
- ActionCastOp
- ActionImplementsOp
- ActionTry
- ActionThrow


## ActionDefineFunction2

ActionDefineFunction2 は、 ActionDefineFunction と似ています。

追加の機能として、関数の Activation オブジェクトで未使用の変数の作成を防ぐことと、数に関するレジスタで局所変数の交換を可能にすることによって関数の処理速度を上げています。

ActionDefineFunction2 では、1 つの関数につき 256 個のプライベートなレジスタを割り当てます。
パラメータかローカル変数をレジスタと置き換えることができます。関数の Activation オブジェクトに保存する値の替わりになります。
（Activation オブジェクトは暗黙的にローカルスコープにあり、中に名前付きの引数・ローカル変数を含みます。Activation オブジェクトの詳細については ECMA-262 をご覧ください。）

| field                     | type                   | bits      | SWF |             |
|---------------------------|------------------------|-----------|-----|-------------|
| ActionDefineFunction2     | [ACTIONRECORDHEADER][] | ...       | 6+  | ActionCode = 0x8E |
| FunctionName              | STRING                 |           | 6+  | 関数の名前。空の場合は anonymous |
| NumParams                 | UI16                   |           | 6+  | パラメータの数 |
| RegisterCount             | UI8                    |           | 6+  | レジスタの割り当て数。最大255。 (0 から 254) |
| PreloadParentFlag         | UB[1]                  |           | 6+  | 0 = _parent をレジスタにプリロードしない, 1 = _parent をレジスタにプリロードする |
| PreloadRootFlag           | UB[1]                  |           | 6+  | 0 = _root をレジスタにプリロードしない, 1 = _root をレジスタにプリロードする |
| SuppressSuperFlag         | UB[1]                  |           | 6+  | 0 = super 変数を作る, 1 = super 変数を作らない |
| PreloadSuperFlag          | UB[1]                  |           | 6+  | 0 = super をレジスタにプリロードしない, 1 = super をレジスタにプリロードする |
| SuppressArgumentsFlag     | UB[1]                  |           | 6+  | 0 = arguments 変数を作る, 1 = arguments 変数を作らない |
| PreloadArgumentsFlag      | UB[1]                  |           | 6+  | 0 = arguments をレジスタにプリロードしない, 1 = arguments をレジスタにプリロードする |
| SuppressThisFlag          | UB[1]                  |           | 6+  | 0 = this 変数を作る, 1 = this 変数を作らない |
| PreloadThisFlag           | UB[1]                  |           | 6+  | 0 = this をレジスタにプリロードしない, 1 = this をレジスタにプリロードする |
| Reserved                  | UB[7]                  |           | 6+  | 常に 0 |
| PreloadGlobalFlag         | UB[1]                  |           | 6+  | 0 = _global をレジスタにプリロードしない, 1 = _global をレジスタにプリロードする |
| Parameters                | REGISTERPARAM[NumParams] |         | 6+  | REGISTERPARAM を参照 |
| codeSize                  | UI16                   |           | 6+  | 続くコードのバイト数 |

### REGISTERPARAM

| field                     | type                   | bits      | SWF |             |
|---------------------------|------------------------|-----------|-----|-------------|
| Register                  | UI8                    | 8         | 6+  | レジスタ番号 |
| ParamName                 | STRING                 | ...       | 6+  | パラメータ名 |

Register がゼロなら、ParamName の名前を持つ変数が activation object に追加されます。
この変数は、ActionGetVariable と ActionSetVariable から参照できます。

Register がゼロ以外ならパラメタはレジスタにコピーされます。
この値は、ActionPush と ActionStoreRegister から参照できます。
変数はアクティベーションオブジェクトに作成されません。

(TODO: 若干意味不明なので検証する)

ActionDefineFunction2を次の関数本体はちょうどActionDefineFunction用として、さらにアクションコードで構成されています。
> The function body following an ActionDefineFunction2 consists of further action codes, just as for ActionDefineFunction.


Flash Playerは、最初にコピーすることで、対応するREGISTERPARAMレコードに指定されたレジスタに各引数をレジスタ番号を選択します。
次に、プリロードされた変数は、1から始まるレジスタにコピーされ、ために、この、引数は、スーパー、_root、_parent、および_global、ならないよういずれかをスキップするプリロードされる。
（SWFファイルは正確にプリロードされた変数で使用される登録指定し、NOパラメーターがこの範囲内にあるレジスタ番号を使用しない、あるいはそのパラメータがプリロードされた変数によって上書きされることを確認する必要があります。）
> Flash Player selects register numbers by first copying each argument into the register specified in the corresponding REGISTERPARAM record.
> Next, the preloaded variables are copied into registers starting at 1, and in the order this, arguments, super, _root, _parent, and _global, skipping any that are not to be preloaded.
> (The SWF file must accurately specify which registers will be used by preloaded variables and ensure that no parameter uses a register number that falls within this range, or else that parameter is overwritten by a preloaded variable.)

NumParamsの値は、パラメータレジスタの数と同じでなければならない。 RegisterCountの値はNumParamsプラスプリロード変数の数と希望するローカル変数レジスタの数を同じにする必要があります。
例えば、NumParamsが2である場合、RegisterCountが6で、PreloadThisFlagは1であり、プリロードルートフラグが1である、REGISTERPARAMレコードは、おそらく、3および4レジスタ1本となり、レジスタを指定する2 _rootされるレジスタ、3と4を登録します第1及び第2のパラメータとなり、レジスタ5及び6は、ローカル変数のためであろう。
> The value of NumParams should equal the number of parameter registers. The value of RegisterCount should equal NumParams plus the number of preloaded variables and the number of local variable registers desired.
> For example, if NumParams is 2, RegisterCount is 6, PreloadThisFlag is 1, and PreloadRootFlag is 1, the REGISTERPARAM records will probably specify registers 3 and 4. Register 1 will be this, register 2 will be _root, registers 3 and 4 will be the first and second parameters, and registers 5 and 6 will be for local variables.

### ActionExtends

| field                     | type                   | bits      | SWF |             |
|---------------------------|------------------------|-----------|-----|-------------|
| ActionExtends             | [ACTIONRECORDHEADER][] | ...       | 6+  | ActionCode = 0x69 |

(TODO: 翻訳)

### ActionCastOp

| field                     | type                   | bits      | SWF |             |
|---------------------------|------------------------|-----------|-----|-------------|
| ActionCastOp              | [ACTIONRECORDHEADER][] | ...       | 6+  | ActionCode = 0x2B |

(TODO: 翻訳)

### ActionImplementsOp

| field                     | type                   | bits      | SWF |             |
|---------------------------|------------------------|-----------|-----|-------------|
| ActionImplementsOp        | [ACTIONRECORDHEADER][] | ...       | 6+  | ActionCode = 0x2C |

(TODO: 翻訳)

### ActionTry

| field                     | type                   | bits      | SWF |             |
|---------------------------|------------------------|-----------|-----|-------------|
| ActionTry                 | [ACTIONRECORDHEADER][] | ...       | 6+  | ActionCode = 0x8F |
| Reserved                  | UB[5]                  | 5         | 6+  | 常に 0 |
| CatchInRegisterFlag       | UB[1]                  | 1         | 6+  | 0 - Do not put caught object into register (instead, store in named variable), 1 - Put caught object into register (do not store in named variable) |
| FinallyBlockFlag          | UB[1]                  | 1         | 6+  | 0 - No finally block, 1 - Has finally block |
| CatchBlockFlag            | UB[1]                  | 1         | 6+  | 0 - No catch block, 1 - Has catch block |
| TrySize                   | UI16                   | 16        | 6+  | Length of the try block |
| CatchSize                 | UI16                   | 16        | 6+  | Length of the catch block |
| FinallySize               | UI16                   | 16        | 6+  | Length of the finally block |
| CatchName                 | String or none         | ...       | 6+  | Name of the catch variable |
| CatchRegister             | UI8 or none            | 8 or 0    | 6+  | Register to catch into |
| TryBody                   | UI8[TrySize]           | TrySize     | 6+ | Body of the try block |
| CatchBody                 | UI8[CatchSize]         | CatchSize   | 6+ | Body of the catch block, if any |
| FinallyBody               | UI8[FinallySize]       | FinallySize | 6+ | Body of the finally block, if any |

(TODO: 翻訳)


### ActionThrow


| field                     | type                   | bits      | SWF |             |
|---------------------------|------------------------|-----------|-----|-------------|
| ActionThrow               | [ACTIONRECORDHEADER][] | ...       | 6+  | ActionCode = 0x2A |
