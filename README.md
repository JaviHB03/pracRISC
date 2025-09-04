; ensamblador en instrucciones RISC para el MCU PIC16f887 a 8MHZ 
;Encender y apagar de forma intercalada dos LED: Rojo y Azul
;Luis Javier Hernadez Bta
    PROCESSOR 16F887
    #include <xc.inc>

; ---------------- CONFIGURACIÓN ----------------
    CONFIG FOSC=INTRC_NOCLKOUT     ; Oscilador interno, sin salida CLKOUT
    CONFIG WDTE=OFF                ; Watchdog Timer off
    CONFIG PWRTE=ON                ; Power-up Timer on
    CONFIG MCLRE=ON                ; MCLR habilitado
    CONFIG CP=OFF, CPD=OFF         ; Código no protegido
    CONFIG BOREN=OFF               ; Brown-out Reset off
    CONFIG IESO=OFF, FCMEN=OFF     ; Sin conmutación, sin monitoreo
    CONFIG LVP=OFF                 ; Low-voltage programming deshabilitado
    CONFIG BOR4V=BOR40V
    CONFIG WRT=OFF

;variables
    PSECT udata_bank0
D1: DS 1
D2: DS 1
D3: DS 1

;Vector Reset
    PSECT resetVec,class=CODE,delta=2
    ORG 0x0000
    GOTO INICIO

;Programa principal
    PSECT code,class=CODE,delta=2

INICIO:
    ; Configuraciones
    ; oscilador a 8 MHz
    BANKSEL OSCCON
    MOVLW 0b01110000        ; IRCF=111 (8 MHz), SCS=00
    MOVWF OSCCON

    ; pines digitales
    BANKSEL ANSEL
    CLRF ANSEL
    CLRF ANSELH

    ; RB0 y RB1 salida
    BANKSEL TRISB
    BCF TRISB,0
    BCF TRISB,1

    ; Apagar LEDs inicio
    BANKSEL PORTB
    CLRF PORTB

MAIN:
    ; Rojo Encendido, Azul Apagado
    BSF PORTB,0
    BCF PORTB,1
    CALL RETARDO

    ; Rojo Apagado, Azul Encedido
    BCF PORTB,0
    BSF PORTB,1
    CALL RETARDO

    GOTO MAIN

; Tiempo ~500 ms a 8 MHz
RETARDO:
    MOVLW   0x04
    MOVWF   D1
D1_LOOP:
    MOVLW   0xFA
    MOVWF   D2
D2_LOOP:
    MOVLW   0xC7
    MOVWF   D3
D3_LOOP:
    NOP
    DECFSZ  D3,F
    GOTO    D3_LOOP
    DECFSZ  D2,F
    GOTO    D2_LOOP
    DECFSZ  D1,F
    GOTO    D1_LOOP
    RETURN

    END
